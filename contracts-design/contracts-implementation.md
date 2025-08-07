# Dexpert 智能合约实现代码

## 1. 项目结构

```
contracts/
├── tokens/
│   ├── DexpertToken.sol
│   └── NFTManager.sol
├── core/
│   ├── ExpertRegistry.sol
│   ├── DatasetMarket.sol
│   ├── ChallengeSystem.sol
│   └── ReputationSystem.sol
├── utils/
│   ├── StakingManager.sol
│   ├── ZKVerifier.sol
│   └── AccessControl.sol
├── interfaces/
│   ├── IDexpertToken.sol
│   ├── IExpertRegistry.sol
│   ├── IDatasetMarket.sol
│   ├── IChallengeSystem.sol
│   ├── IReputationSystem.sol
│   ├── IStakingManager.sol
│   └── INFTManager.sol
└── libraries/
    ├── ReputationLib.sol
    ├── ChallengeLib.sol
    └── DatasetLib.sol
```

## 2. 核心合约实现

### 2.1 DexpertToken.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts-upgradeable/token/ERC20/ERC20Upgradeable.sol";
import "@openzeppelin/contracts-upgradeable/token/ERC20/extensions/ERC20BurnableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/token/ERC20/extensions/ERC20PausableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";

contract DexpertToken is 
    Initializable,
    ERC20Upgradeable,
    ERC20BurnableUpgradeable,
    ERC20PausableUpgradeable,
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable
{
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    bytes32 public constant BLACKLIST_ROLE = keccak256("BLACKLIST_ROLE");
    
    uint256 public constant MAX_SUPPLY = 1_000_000_000 * 10**18; // 10亿代币
    
    mapping(address => bool) private _blacklisted;
    
    // 事件
    event TokensMinted(address indexed to, uint256 amount);
    event TokensBurned(address indexed from, uint256 amount);
    event AddressBlacklisted(address indexed account);
    event AddressWhitelisted(address indexed account);
    
    // 错误定义
    error ExceedsMaxSupply(uint256 requested, uint256 available);
    error AddressBlacklisted(address account);
    error ZeroAddress();
    error ZeroAmount();
    
    function initialize(
        string memory name,
        string memory symbol,
        address admin
    ) public initializer {
        __ERC20_init(name, symbol);
        __ERC20Burnable_init();
        __ERC20Pausable_init();
        __AccessControl_init();
        __ReentrancyGuard_init();
        
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
        _grantRole(MINTER_ROLE, admin);
        _grantRole(PAUSER_ROLE, admin);
        _grantRole(BLACKLIST_ROLE, admin);
    }
    
    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        if (to == address(0)) revert ZeroAddress();
        if (amount == 0) revert ZeroAmount();
        if (totalSupply() + amount > MAX_SUPPLY) {
            revert ExceedsMaxSupply(amount, MAX_SUPPLY - totalSupply());
        }
        
        _mint(to, amount);
        emit TokensMinted(to, amount);
    }
    
    function burn(uint256 amount) public override {
        super.burn(amount);
        emit TokensBurned(msg.sender, amount);
    }
    
    function burnFrom(address account, uint256 amount) public override {
        super.burnFrom(account, amount);
        emit TokensBurned(account, amount);
    }
    
    function blacklistAddress(address account) external onlyRole(BLACKLIST_ROLE) {
        if (account == address(0)) revert ZeroAddress();
        _blacklisted[account] = true;
        emit AddressBlacklisted(account);
    }
    
    function whitelistAddress(address account) external onlyRole(BLACKLIST_ROLE) {
        if (account == address(0)) revert ZeroAddress();
        _blacklisted[account] = false;
        emit AddressWhitelisted(account);
    }
    
    function isBlacklisted(address account) external view returns (bool) {
        return _blacklisted[account];
    }
    
    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }
    
    function remainingSupply() external view returns (uint256) {
        return MAX_SUPPLY - totalSupply();
    }
    
    function maxSupply() external pure returns (uint256) {
        return MAX_SUPPLY;
    }
    
    // 重写转账函数以检查黑名单
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 amount
    ) internal override(ERC20Upgradeable, ERC20PausableUpgradeable) {
        if (_blacklisted[from]) revert AddressBlacklisted(from);
        if (_blacklisted[to]) revert AddressBlacklisted(to);
        
        super._beforeTokenTransfer(from, to, amount);
    }
    
    function version() external pure returns (string memory) {
        return "1.0.0";
    }
}
```

### 2.2 ExpertRegistry.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/PausableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "../interfaces/IStakingManager.sol";
import "../interfaces/IReputationSystem.sol";
import "../interfaces/IZKVerifier.sol";

contract ExpertRegistry is 
    Initializable,
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable,
    PausableUpgradeable
{
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    bytes32 public constant VERIFIER_ROLE = keccak256("VERIFIER_ROLE");
    
    enum ExpertStatus { Pending, Active, Suspended, Slashed, Retired }
    enum CertificationType { Staking, Invitation, ZKProof }
    
    struct ExpertInfo {
        address expertAddress;
        bytes32 zkCommitment;
        uint256 stakedAmount;
        uint256 reputationScore;
        ExpertStatus status;
        CertificationType certType;
        string[] domains;
        uint256 registrationTime;
        uint256 lastActiveTime;
    }
    
    struct StakingRequirement {
        uint256 minAmount;
        uint256 lockPeriod;
    }
    
    // 状态变量
    mapping(address => ExpertInfo) public experts;
    mapping(address => StakingRequirement) public stakingRequirements;
    mapping(string => address[]) public expertsByDomain;
    mapping(bytes32 => bool) public usedInvitationCodes;
    
    address[] public expertList;
    uint256 public totalExperts;
    
    // 依赖合约
    IStakingManager public stakingManager;
    IReputationSystem public reputationSystem;
    IZKVerifier public zkVerifier;
    
    // 事件
    event ExpertRegistered(
        address indexed expert,
        CertificationType certType,
        string[] domains
    );
    event ExpertStatusChanged(
        address indexed expert,
        ExpertStatus oldStatus,
        ExpertStatus newStatus
    );
    event ExpertDomainsUpdated(address indexed expert, string[] newDomains);
    event StakingRequirementUpdated(
        address indexed token,
        uint256 minAmount,
        uint256 lockPeriod
    );
    event ZKProofVerified(address indexed expert, bytes32 commitment);
    event ReputationScoreUpdated(
        address indexed expert,
        uint256 oldScore,
        uint256 newScore
    );
    
    // 错误定义
    error ExpertAlreadyRegistered(address expert);
    error ExpertNotFound(address expert);
    error InvalidStakeAmount(uint256 provided, uint256 required);
    error InvalidZKProof(bytes32 commitment);
    error ExpertSuspended(address expert);
    error InvalidInvitationCode(bytes32 code);
    error InvitationCodeAlreadyUsed(bytes32 code);
    error InvalidDomains();
    error UnauthorizedStatusChange(address expert, ExpertStatus status);
    
    function initialize(
        address _stakingManager,
        address _reputationSystem,
        address _zkVerifier,
        address admin
    ) public initializer {
        __AccessControl_init();
        __ReentrancyGuard_init();
        __Pausable_init();
        
        stakingManager = IStakingManager(_stakingManager);
        reputationSystem = IReputationSystem(_reputationSystem);
        zkVerifier = IZKVerifier(_zkVerifier);
        
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
        _grantRole(ADMIN_ROLE, admin);
        _grantRole(VERIFIER_ROLE, admin);
    }
    
    function registerExpertByStaking(
        address token,
        uint256 amount,
        string[] calldata domains
    ) external nonReentrant whenNotPaused {
        if (experts[msg.sender].expertAddress != address(0)) {
            revert ExpertAlreadyRegistered(msg.sender);
        }
        if (domains.length == 0) revert InvalidDomains();
        
        StakingRequirement memory requirement = stakingRequirements[token];
        if (amount < requirement.minAmount) {
            revert InvalidStakeAmount(amount, requirement.minAmount);
        }
        
        // 执行质押
        stakingManager.stake(msg.sender, token, amount);
        
        // 注册专家
        _registerExpert(msg.sender, CertificationType.Staking, domains);
        experts[msg.sender].stakedAmount = amount;
    }
    
    function registerExpertByZKProof(
        bytes32 zkCommitment,
        bytes calldata zkProof,
        string[] calldata domains
    ) external nonReentrant whenNotPaused {
        if (experts[msg.sender].expertAddress != address(0)) {
            revert ExpertAlreadyRegistered(msg.sender);
        }
        if (domains.length == 0) revert InvalidDomains();
        
        // 验证ZK证明
        if (!zkVerifier.verifyProof(zkCommitment, zkProof)) {
            revert InvalidZKProof(zkCommitment);
        }
        
        // 注册专家
        _registerExpert(msg.sender, CertificationType.ZKProof, domains);
        experts[msg.sender].zkCommitment = zkCommitment;
        
        emit ZKProofVerified(msg.sender, zkCommitment);
    }
    
    function registerExpertByInvitation(
        address expertAddress,
        bytes32 invitationCode,
        string[] calldata domains
    ) external onlyRole(VERIFIER_ROLE) nonReentrant whenNotPaused {
        if (experts[expertAddress].expertAddress != address(0)) {
            revert ExpertAlreadyRegistered(expertAddress);
        }
        if (domains.length == 0) revert InvalidDomains();
        if (usedInvitationCodes[invitationCode]) {
            revert InvitationCodeAlreadyUsed(invitationCode);
        }
        
        // 标记邀请码为已使用
        usedInvitationCodes[invitationCode] = true;
        
        // 注册专家
        _registerExpert(expertAddress, CertificationType.Invitation, domains);
    }
    
    function _registerExpert(
        address expertAddress,
        CertificationType certType,
        string[] calldata domains
    ) internal {
        ExpertInfo storage expert = experts[expertAddress];
        expert.expertAddress = expertAddress;
        expert.status = ExpertStatus.Active;
        expert.certType = certType;
        expert.domains = domains;
        expert.registrationTime = block.timestamp;
        expert.lastActiveTime = block.timestamp;
        expert.reputationScore = 1000; // 初始声誉分数
        
        expertList.push(expertAddress);
        totalExperts++;
        
        // 添加到域分类
        for (uint256 i = 0; i < domains.length; i++) {
            expertsByDomain[domains[i]].push(expertAddress);
        }
        
        // 初始化声誉系统
        reputationSystem.initializeExpert(expertAddress, 1000);
        
        emit ExpertRegistered(expertAddress, certType, domains);
    }
    
    function updateExpertStatus(
        address expertAddress,
        ExpertStatus newStatus
    ) external onlyRole(ADMIN_ROLE) {
        if (experts[expertAddress].expertAddress == address(0)) {
            revert ExpertNotFound(expertAddress);
        }
        
        ExpertStatus oldStatus = experts[expertAddress].status;
        experts[expertAddress].status = newStatus;
        
        emit ExpertStatusChanged(expertAddress, oldStatus, newStatus);
    }
    
    function updateExpertDomains(
        address expertAddress,
        string[] calldata newDomains
    ) external {
        if (msg.sender != expertAddress && !hasRole(ADMIN_ROLE, msg.sender)) {
            revert UnauthorizedStatusChange(expertAddress, experts[expertAddress].status);
        }
        if (experts[expertAddress].expertAddress == address(0)) {
            revert ExpertNotFound(expertAddress);
        }
        if (newDomains.length == 0) revert InvalidDomains();
        
        // 从旧域中移除
        string[] memory oldDomains = experts[expertAddress].domains;
        for (uint256 i = 0; i < oldDomains.length; i++) {
            _removeExpertFromDomain(expertAddress, oldDomains[i]);
        }
        
        // 添加到新域
        experts[expertAddress].domains = newDomains;
        for (uint256 i = 0; i < newDomains.length; i++) {
            expertsByDomain[newDomains[i]].push(expertAddress);
        }
        
        emit ExpertDomainsUpdated(expertAddress, newDomains);
    }
    
    function updateReputationScore(
        address expertAddress,
        uint256 newScore
    ) external {
        require(
            msg.sender == address(reputationSystem) || hasRole(ADMIN_ROLE, msg.sender),
            "Unauthorized"
        );
        
        if (experts[expertAddress].expertAddress == address(0)) {
            revert ExpertNotFound(expertAddress);
        }
        
        uint256 oldScore = experts[expertAddress].reputationScore;
        experts[expertAddress].reputationScore = newScore;
        
        emit ReputationScoreUpdated(expertAddress, oldScore, newScore);
    }
    
    function _removeExpertFromDomain(address expertAddress, string memory domain) internal {
        address[] storage domainExperts = expertsByDomain[domain];
        for (uint256 i = 0; i < domainExperts.length; i++) {
            if (domainExperts[i] == expertAddress) {
                domainExperts[i] = domainExperts[domainExperts.length - 1];
                domainExperts.pop();
                break;
            }
        }
    }
    
    // 查询函数
    function isValidExpert(address expertAddress) external view returns (bool) {
        return experts[expertAddress].expertAddress != address(0) &&
               experts[expertAddress].status == ExpertStatus.Active;
    }
    
    function getExpertInfo(address expertAddress) external view returns (ExpertInfo memory) {
        return experts[expertAddress];
    }
    
    function getExpertsByDomain(string calldata domain) external view returns (address[] memory) {
        return expertsByDomain[domain];
    }
    
    function getActiveExperts() external view returns (address[] memory) {
        address[] memory activeExperts = new address[](totalExperts);
        uint256 count = 0;
        
        for (uint256 i = 0; i < expertList.length; i++) {
            if (experts[expertList[i]].status == ExpertStatus.Active) {
                activeExperts[count] = expertList[i];
                count++;
            }
        }
        
        // 调整数组大小
        assembly {
            mstore(activeExperts, count)
        }
        
        return activeExperts;
    }
    
    function getStakingRequirement(address token) external view returns (uint256 minAmount, uint256 lockPeriod) {
        StakingRequirement memory requirement = stakingRequirements[token];
        return (requirement.minAmount, requirement.lockPeriod);
    }
    
    function updateStakingRequirement(
        address token,
        uint256 minAmount,
        uint256 lockPeriod
    ) external onlyRole(ADMIN_ROLE) {
        stakingRequirements[token] = StakingRequirement(minAmount, lockPeriod);
        emit StakingRequirementUpdated(token, minAmount, lockPeriod);
    }
    
    // 管理函数
    function updateDependencies(
        address _stakingManager,
        address _reputationSystem,
        address _zkVerifier
    ) external onlyRole(ADMIN_ROLE) {
        if (_stakingManager != address(0)) {
            stakingManager = IStakingManager(_stakingManager);
        }
        if (_reputationSystem != address(0)) {
            reputationSystem = IReputationSystem(_reputationSystem);
        }
        if (_zkVerifier != address(0)) {
            zkVerifier = IZKVerifier(_zkVerifier);
        }
    }
    
    function pause() external onlyRole(ADMIN_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(ADMIN_ROLE) {
        _unpause();
    }
    
    function version() external pure returns (string memory) {
        return "1.0.0";
    }
}
```

### 2.3 DatasetMarket.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/ReentrancyGuardUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/security/PausableUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts/token/ERC20/IERC20.sol";
import "../interfaces/IExpertRegistry.sol";
import "../interfaces/INFTManager.sol";

contract DatasetMarket is 
    Initializable,
    AccessControlUpgradeable,
    ReentrancyGuardUpgradeable,
    PausableUpgradeable
{
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    bytes32 public constant OPERATOR_ROLE = keccak256("OPERATOR_ROLE");
    
    struct DatasetInfo {
        uint256 datasetId;
        address owner;
        string metadataURI;
        string dataURI;
        uint256 price;
        uint256 totalSales;
        uint256 averageRating;
        uint256 ratingCount;
        bool isActive;
        uint256 createdAt;
        string[] tags;
        string category;
    }
    
    struct PurchaseInfo {
        uint256 purchaseId;
        uint256 datasetId;
        address buyer;
        uint256 price;
        uint256 timestamp;
        uint256 accessTokenId;
    }
    
    struct Rating {
        address rater;
        uint256 rating;
        string review;
        uint256 timestamp;
    }
    
    // 状态变量
    mapping(uint256 => DatasetInfo) public datasets;
    mapping(uint256 => PurchaseInfo) public purchases;
    mapping(uint256 => mapping(address => Rating)) public ratings;
    mapping(address => uint256[]) public userDatasets;
    mapping(address => uint256[]) public userPurchases;
    mapping(string => uint256[]) public datasetsByCategory;
    mapping(address => mapping(uint256 => bool)) public hasAccess;
    
    uint256 public nextDatasetId;
    uint256 public nextPurchaseId;
    uint256 public platformFeeRate; // 基点 (10000 = 100%)
    uint256 public totalSales;
    uint256 public totalVolume;
    
    // 依赖合约
    IERC20 public paymentToken;
    IExpertRegistry public expertRegistry;
    INFTManager public nftManager;
    address public feeRecipient;
    
    // 事件
    event DatasetListed(
        uint256 indexed datasetId,
        address indexed owner,
        uint256 price,
        string category
    );
    event DatasetUpdated(
        uint256 indexed datasetId,
        uint256 newPrice,
        string newMetadataURI
    );
    event DatasetStatusChanged(uint256 indexed datasetId, bool isActive);
    event DatasetPurchased(
        uint256 indexed datasetId,
        address indexed buyer,
        uint256 price,
        uint256 accessTokenId
    );
    event DatasetRated(
        uint256 indexed datasetId,
        address indexed rater,
        uint256 rating,
        string review
    );
    event RatingUpdated(
        uint256 indexed datasetId,
        address indexed rater,
        uint256 oldRating,
        uint256 newRating
    );
    event PlatformFeeUpdated(uint256 oldFeeRate, uint256 newFeeRate);
    
    // 错误定义
    error DatasetNotFound(uint256 datasetId);
    error DatasetNotActive(uint256 datasetId);
    error UnauthorizedDatasetAccess(address user, uint256 datasetId);
    error InvalidPrice(uint256 price);
    error AlreadyPurchased(address buyer, uint256 datasetId);
    error InvalidRating(uint256 rating);
    error NotDatasetOwner(address caller, uint256 datasetId);
    error InsufficientBalance(uint256 available, uint256 required);
    error InvalidFeeRate(uint256 feeRate);
    error EmptyMetadata();
    error EmptyCategory();
    error OnlyValidExpert();
    
    function initialize(
        address _paymentToken,
        address _expertRegistry,
        address _nftManager,
        address _feeRecipient,
        uint256 _platformFeeRate,
        address admin
    ) public initializer {
        __AccessControl_init();
        __ReentrancyGuard_init();
        __Pausable_init();
        
        paymentToken = IERC20(_paymentToken);
        expertRegistry = IExpertRegistry(_expertRegistry);
        nftManager = INFTManager(_nftManager);
        feeRecipient = _feeRecipient;
        platformFeeRate = _platformFeeRate;
        nextDatasetId = 1;
        nextPurchaseId = 1;
        
        _grantRole(DEFAULT_ADMIN_ROLE, admin);
        _grantRole(ADMIN_ROLE, admin);
        _grantRole(OPERATOR_ROLE, admin);
    }
    
    function listDataset(
        string calldata metadataURI,
        string calldata dataURI,
        uint256 price,
        string[] calldata tags,
        string calldata category
    ) external nonReentrant whenNotPaused returns (uint256 datasetId) {
        if (!expertRegistry.isValidExpert(msg.sender)) {
            revert OnlyValidExpert();
        }
        if (bytes(metadataURI).length == 0) revert EmptyMetadata();
        if (bytes(category).length == 0) revert EmptyCategory();
        if (price == 0) revert InvalidPrice(price);
        
        datasetId = nextDatasetId++;
        
        DatasetInfo storage dataset = datasets[datasetId];
        dataset.datasetId = datasetId;
        dataset.owner = msg.sender;
        dataset.metadataURI = metadataURI;
        dataset.dataURI = dataURI;
        dataset.price = price;
        dataset.isActive = true;
        dataset.createdAt = block.timestamp;
        dataset.tags = tags;
        dataset.category = category;
        
        userDatasets[msg.sender].push(datasetId);
        datasetsByCategory[category].push(datasetId);
        
        emit DatasetListed(datasetId, msg.sender, price, category);
        
        return datasetId;
    }
    
    function updateDatasetPrice(
        uint256 datasetId,
        uint256 newPrice
    ) external {
        if (datasets[datasetId].owner != msg.sender) {
            revert NotDatasetOwner(msg.sender, datasetId);
        }
        if (newPrice == 0) revert InvalidPrice(newPrice);
        
        datasets[datasetId].price = newPrice;
        
        emit DatasetUpdated(datasetId, newPrice, datasets[datasetId].metadataURI);
    }
    
    function updateDatasetMetadata(
        uint256 datasetId,
        string calldata newMetadataURI
    ) external {
        if (datasets[datasetId].owner != msg.sender) {
            revert NotDatasetOwner(msg.sender, datasetId);
        }
        if (bytes(newMetadataURI).length == 0) revert EmptyMetadata();
        
        datasets[datasetId].metadataURI = newMetadataURI;
        
        emit DatasetUpdated(datasetId, datasets[datasetId].price, newMetadataURI);
    }
    
    function deactivateDataset(uint256 datasetId) external {
        if (datasets[datasetId].owner != msg.sender && !hasRole(ADMIN_ROLE, msg.sender)) {
            revert NotDatasetOwner(msg.sender, datasetId);
        }
        
        datasets[datasetId].isActive = false;
        emit DatasetStatusChanged(datasetId, false);
    }
    
    function reactivateDataset(uint256 datasetId) external {
        if (datasets[datasetId].owner != msg.sender) {
            revert NotDatasetOwner(msg.sender, datasetId);
        }
        
        datasets[datasetId].isActive = true;
        emit DatasetStatusChanged(datasetId, true);
    }
    
    function purchaseDataset(uint256 datasetId) external nonReentrant whenNotPaused {
        DatasetInfo storage dataset = datasets[datasetId];
        
        if (dataset.owner == address(0)) revert DatasetNotFound(datasetId);
        if (!dataset.isActive) revert DatasetNotActive(datasetId);
        if (hasAccess[msg.sender][datasetId]) {
            revert AlreadyPurchased(msg.sender, datasetId);
        }
        
        uint256 price = dataset.price;
        uint256 platformFee = (price * platformFeeRate) / 10000;
        uint256 ownerAmount = price - platformFee;
        
        // 检查余额
        if (paymentToken.balanceOf(msg.sender) < price) {
            revert InsufficientBalance(paymentToken.balanceOf(msg.sender), price);
        }
        
        // 转账
        require(paymentToken.transferFrom(msg.sender, dataset.owner, ownerAmount), "Transfer to owner failed");
        if (platformFee > 0) {
            require(paymentToken.transferFrom(msg.sender, feeRecipient, platformFee), "Transfer fee failed");
        }
        
        // 铸造访问NFT
        uint256 accessTokenId = nftManager.mintAccessToken(
            msg.sender,
            datasetId,
            dataset.metadataURI
        );
        
        // 记录购买信息
        uint256 purchaseId = nextPurchaseId++;
        purchases[purchaseId] = PurchaseInfo({
            purchaseId: purchaseId,
            datasetId: datasetId,
            buyer: msg.sender,
            price: price,
            timestamp: block.timestamp,
            accessTokenId: accessTokenId
        });
        
        // 更新状态
        hasAccess[msg.sender][datasetId] = true;
        userPurchases[msg.sender].push(purchaseId);
        dataset.totalSales++;
        totalSales++;
        totalVolume += price;
        
        emit DatasetPurchased(datasetId, msg.sender, price, accessTokenId);
    }
    
    function batchPurchaseDatasets(uint256[] calldata datasetIds) external nonReentrant whenNotPaused {
        uint256 totalCost = 0;
        
        // 计算总成本
        for (uint256 i = 0; i < datasetIds.length; i++) {
            uint256 datasetId = datasetIds[i];
            DatasetInfo storage dataset = datasets[datasetId];
            
            if (dataset.owner == address(0)) revert DatasetNotFound(datasetId);
            if (!dataset.isActive) revert DatasetNotActive(datasetId);
            if (hasAccess[msg.sender][datasetId]) {
                revert AlreadyPurchased(msg.sender, datasetId);
            }
            
            totalCost += dataset.price;
        }
        
        // 检查余额
        if (paymentToken.balanceOf(msg.sender) < totalCost) {
            revert InsufficientBalance(paymentToken.balanceOf(msg.sender), totalCost);
        }
        
        // 执行批量购买
        for (uint256 i = 0; i < datasetIds.length; i++) {
            _executePurchase(datasetIds[i]);
        }
    }
    
    function _executePurchase(uint256 datasetId) internal {
        DatasetInfo storage dataset = datasets[datasetId];
        uint256 price = dataset.price;
        uint256 platformFee = (price * platformFeeRate) / 10000;
        uint256 ownerAmount = price - platformFee;
        
        // 转账
        require(paymentToken.transferFrom(msg.sender, dataset.owner, ownerAmount), "Transfer to owner failed");
        if (platformFee > 0) {
            require(paymentToken.transferFrom(msg.sender, feeRecipient, platformFee), "Transfer fee failed");
        }
        
        // 铸造访问NFT
        uint256 accessTokenId = nftManager.mintAccessToken(
            msg.sender,
            datasetId,
            dataset.metadataURI
        );
        
        // 记录购买信息
        uint256 purchaseId = nextPurchaseId++;
        purchases[purchaseId] = PurchaseInfo({
            purchaseId: purchaseId,
            datasetId: datasetId,
            buyer: msg.sender,
            price: price,
            timestamp: block.timestamp,
            accessTokenId: accessTokenId
        });
        
        // 更新状态
        hasAccess[msg.sender][datasetId] = true;
        userPurchases[msg.sender].push(purchaseId);
        dataset.totalSales++;
        totalSales++;
        totalVolume += price;
        
        emit DatasetPurchased(datasetId, msg.sender, price, accessTokenId);
    }
    
    function rateDataset(
        uint256 datasetId,
        uint256 rating,
        string calldata review
    ) external {
        if (datasets[datasetId].owner == address(0)) revert DatasetNotFound(datasetId);
        if (!hasAccess[msg.sender][datasetId]) {
            revert UnauthorizedDatasetAccess(msg.sender, datasetId);
        }
        if (rating == 0 || rating > 5) revert InvalidRating(rating);
        
        Rating storage userRating = ratings[datasetId][msg.sender];
        bool isNewRating = userRating.rater == address(0);
        
        if (isNewRating) {
            // 新评分
            userRating.rater = msg.sender;
            userRating.rating = rating;
            userRating.review = review;
            userRating.timestamp = block.timestamp;
            
            DatasetInfo storage dataset = datasets[datasetId];
            dataset.averageRating = ((dataset.averageRating * dataset.ratingCount) + rating) / (dataset.ratingCount + 1);
            dataset.ratingCount++;
            
            emit DatasetRated(datasetId, msg.sender, rating, review);
        } else {
            // 更新评分
            uint256 oldRating = userRating.rating;
            userRating.rating = rating;
            userRating.review = review;
            userRating.timestamp = block.timestamp;
            
            DatasetInfo storage dataset = datasets[datasetId];
            dataset.averageRating = ((dataset.averageRating * dataset.ratingCount) - oldRating + rating) / dataset.ratingCount;
            
            emit RatingUpdated(datasetId, msg.sender, oldRating, rating);
        }
    }
    
    // 查询函数
    function getDatasetInfo(uint256 datasetId) external view returns (DatasetInfo memory) {
        return datasets[datasetId];
    }
    
    function getPurchaseInfo(uint256 purchaseId) external view returns (PurchaseInfo memory) {
        return purchases[purchaseId];
    }
    
    function getUserDatasets(address user) external view returns (uint256[] memory) {
        return userDatasets[user];
    }
    
    function getUserPurchases(address user) external view returns (uint256[] memory) {
        return userPurchases[user];
    }
    
    function getDatasetsByCategory(string calldata category) external view returns (uint256[] memory) {
        return datasetsByCategory[category];
    }
    
    function searchDatasets(string calldata keyword) external view returns (uint256[] memory) {
        // 简化的搜索实现，实际应用中可能需要更复杂的搜索逻辑
        uint256[] memory results = new uint256[](nextDatasetId - 1);
        uint256 count = 0;
        
        for (uint256 i = 1; i < nextDatasetId; i++) {
            if (datasets[i].isActive && _containsKeyword(datasets[i].metadataURI, keyword)) {
                results[count] = i;
                count++;
            }
        }
        
        // 调整数组大小
        assembly {
            mstore(results, count)
        }
        
        return results;
    }
    
    function _containsKeyword(string memory text, string memory keyword) internal pure returns (bool) {
        bytes memory textBytes = bytes(text);
        bytes memory keywordBytes = bytes(keyword);
        
        if (keywordBytes.length > textBytes.length) return false;
        if (keywordBytes.length == 0) return true;
        
        for (uint256 i = 0; i <= textBytes.length - keywordBytes.length; i++) {
            bool found = true;
            for (uint256 j = 0; j < keywordBytes.length; j++) {
                if (textBytes[i + j] != keywordBytes[j]) {
                    found = false;
                    break;
                }
            }
            if (found) return true;
        }
        
        return false;
    }
    
    function getTotalDatasets() external view returns (uint256) {
        return nextDatasetId - 1;
    }
    
    function getTopRatedDatasets(uint256 limit) external view returns (uint256[] memory) {
        uint256[] memory topRated = new uint256[](limit);
        uint256 count = 0;
        uint256 minRating = 0;
        
        for (uint256 i = 1; i < nextDatasetId && count < limit; i++) {
            if (datasets[i].isActive && datasets[i].averageRating > minRating) {
                // 插入排序
                uint256 insertPos = count;
                for (uint256 j = 0; j < count; j++) {
                    if (datasets[i].averageRating > datasets[topRated[j]].averageRating) {
                        insertPos = j;
                        break;
                    }
                }
                
                // 移动元素
                for (uint256 k = count; k > insertPos; k--) {
                    if (k < limit) topRated[k] = topRated[k - 1];
                }
                
                topRated[insertPos] = i;
                if (count < limit) count++;
                
                if (count == limit) {
                    minRating = datasets[topRated[limit - 1]].averageRating;
                }
            }
        }
        
        // 调整数组大小
        assembly {
            mstore(topRated, count)
        }
        
        return topRated;
    }
    
    function getBestSellingDatasets(uint256 limit) external view returns (uint256[] memory) {
        uint256[] memory bestSelling = new uint256[](limit);
        uint256 count = 0;
        uint256 minSales = 0;
        
        for (uint256 i = 1; i < nextDatasetId && count < limit; i++) {
            if (datasets[i].isActive && datasets[i].totalSales > minSales) {
                // 插入排序
                uint256 insertPos = count;
                for (uint256 j = 0; j < count; j++) {
                    if (datasets[i].totalSales > datasets[bestSelling[j]].totalSales) {
                        insertPos = j;
                        break;
                    }
                }
                
                // 移动元素
                for (uint256 k = count; k > insertPos; k--) {
                    if (k < limit) bestSelling[k] = bestSelling[k - 1];
                }
                
                bestSelling[insertPos] = i;
                if (count < limit) count++;
                
                if (count == limit) {
                    minSales = datasets[bestSelling[limit - 1]].totalSales;
                }
            }
        }
        
        // 调整数组大小
        assembly {
            mstore(bestSelling, count)
        }
        
        return bestSelling;
    }
    
    function getPlatformFeeRate() external view returns (uint256) {
        return platformFeeRate;
    }
    
    function updatePlatformFeeRate(uint256 newFeeRate) external onlyRole(ADMIN_ROLE) {
        if (newFeeRate > 1000) revert InvalidFeeRate(newFeeRate); // 最大10%
        
        uint256 oldFeeRate = platformFeeRate;
        platformFeeRate = newFeeRate;
        
        emit PlatformFeeUpdated(oldFeeRate, newFeeRate);
    }
    
    function updateFeeRecipient(address newFeeRecipient) external onlyRole(ADMIN_ROLE) {
        require(newFeeRecipient != address(0), "Invalid fee recipient");
        feeRecipient = newFeeRecipient;
    }
    
    function pause() external onlyRole(ADMIN_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(ADMIN_ROLE) {
        _unpause();
    }
    
    function version() external pure returns (string memory) {
        return "1.0.0";
    }
}
```

## 3. 部署脚本示例

### 3.1 Hardhat部署脚本

```javascript
// scripts/deploy.js
const { ethers, upgrades } = require("hardhat");

async function main() {
    const [deployer] = await ethers.getSigners();
    console.log("Deploying contracts with account:", deployer.address);
    
    // 1. 部署DexpertToken
    console.log("Deploying DexpertToken...");
    const DexpertToken = await ethers.getContractFactory("DexpertToken");
    const dexpertToken = await upgrades.deployProxy(
        DexpertToken,
        ["Dexpert Token", "DXPT", deployer.address],
        { initializer: "initialize" }
    );
    await dexpertToken.deployed();
    console.log("DexpertToken deployed to:", dexpertToken.address);
    
    // 2. 部署StakingManager
    console.log("Deploying StakingManager...");
    const StakingManager = await ethers.getContractFactory("StakingManager");
    const stakingManager = await upgrades.deployProxy(
        StakingManager,
        [dexpertToken.address, deployer.address],
        { initializer: "initialize" }
    );
    await stakingManager.deployed();
    console.log("StakingManager deployed to:", stakingManager.address);
    
    // 3. 部署ReputationSystem
    console.log("Deploying ReputationSystem...");
    const ReputationSystem = await ethers.getContractFactory("ReputationSystem");
    const reputationSystem = await upgrades.deployProxy(
        ReputationSystem,
        [deployer.address],
        { initializer: "initialize" }
    );
    await reputationSystem.deployed();
    console.log("ReputationSystem deployed to:", reputationSystem.address);
    
    // 4. 部署ZKVerifier
    console.log("Deploying ZKVerifier...");
    const ZKVerifier = await ethers.getContractFactory("ZKVerifier");
    const zkVerifier = await ZKVerifier.deploy();
    await zkVerifier.deployed();
    console.log("ZKVerifier deployed to:", zkVerifier.address);
    
    // 5. 部署ExpertRegistry
    console.log("Deploying ExpertRegistry...");
    const ExpertRegistry = await ethers.getContractFactory("ExpertRegistry");
    const expertRegistry = await upgrades.deployProxy(
        ExpertRegistry,
        [
            stakingManager.address,
            reputationSystem.address,
            zkVerifier.address,
            deployer.address
        ],
        { initializer: "initialize" }
    );
    await expertRegistry.deployed();
    console.log("ExpertRegistry deployed to:", expertRegistry.address);
    
    // 6. 部署NFTManager
    console.log("Deploying NFTManager...");
    const NFTManager = await ethers.getContractFactory("NFTManager");
    const nftManager = await upgrades.deployProxy(
        NFTManager,
        ["Dexpert Access NFT", "DXNFT", deployer.address],
        { initializer: "initialize" }
    );
    await nftManager.deployed();
    console.log("NFTManager deployed to:", nftManager.address);
    
    // 7. 部署DatasetMarket
    console.log("Deploying DatasetMarket...");
    const DatasetMarket = await ethers.getContractFactory("DatasetMarket");
    const datasetMarket = await upgrades.deployProxy(
        DatasetMarket,
        [
            dexpertToken.address,
            expertRegistry.address,
            nftManager.address,
            deployer.address, // fee recipient
            300, // 3% platform fee
            deployer.address
        ],
        { initializer: "initialize" }
    );
    await datasetMarket.deployed();
    console.log("DatasetMarket deployed to:", datasetMarket.address);
    
    // 8. 部署ChallengeSystem
    console.log("Deploying ChallengeSystem...");
    const ChallengeSystem = await ethers.getContractFactory("ChallengeSystem");
    const challengeSystem = await upgrades.deployProxy(
        ChallengeSystem,
        [
            expertRegistry.address,
            datasetMarket.address,
            stakingManager.address,
            dexpertToken.address,
            deployer.address
        ],
        { initializer: "initialize" }
    );
    await challengeSystem.deployed();
    console.log("ChallengeSystem deployed to:", challengeSystem.address);
    
    // 配置权限和依赖关系
    console.log("Configuring permissions and dependencies...");
    
    // 给StakingManager铸币权限
    await dexpertToken.grantRole(await dexpertToken.MINTER_ROLE(), stakingManager.address);
    
    // 给DatasetMarket NFT铸造权限
    await nftManager.grantRole(await nftManager.MINTER_ROLE(), datasetMarket.address);
    
    // 给ReputationSystem NFT铸造权限
    await nftManager.grantRole(await nftManager.MINTER_ROLE(), reputationSystem.address);
    
    // 设置质押要求
    await expertRegistry.updateStakingRequirement(
        dexpertToken.address,
        ethers.utils.parseEther("1000"), // 1000 DXPT
        30 * 24 * 60 * 60 // 30天锁定期
    );
    
    console.log("\n=== Deployment Summary ===");
    console.log("DexpertToken:", dexpertToken.address);
    console.log("StakingManager:", stakingManager.address);
    console.log("ReputationSystem:", reputationSystem.address);
    console.log("ZKVerifier:", zkVerifier.address);
    console.log("ExpertRegistry:", expertRegistry.address);
    console.log("NFTManager:", nftManager.address);
    console.log("DatasetMarket:", datasetMarket.address);
    console.log("ChallengeSystem:", challengeSystem.address);
    
    // 保存部署地址到文件
    const deploymentInfo = {
        network: hre.network.name,
        deployer: deployer.address,
        contracts: {
            DexpertToken: dexpertToken.address,
            StakingManager: stakingManager.address,
            ReputationSystem: reputationSystem.address,
            ZKVerifier: zkVerifier.address,
            ExpertRegistry: expertRegistry.address,
            NFTManager: nftManager.address,
            DatasetMarket: datasetMarket.address,
            ChallengeSystem: challengeSystem.address
        },
        timestamp: new Date().toISOString()
    };
    
    const fs = require('fs');
    fs.writeFileSync(
        `deployments/${hre.network.name}.json`,
        JSON.stringify(deploymentInfo, null, 2)
    );
    
    console.log(`\nDeployment info saved to deployments/${hre.network.name}.json`);
}

main()
    .then(() => process.exit(0))
    .catch((error) => {
        console.error(error);
        process.exit(1);
    });
```

### 3.2 Foundry部署脚本

```solidity
// script/Deploy.s.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "forge-std/Script.sol";
import "../contracts/tokens/DexpertToken.sol";
import "../contracts/core/ExpertRegistry.sol";
import "../contracts/core/DatasetMarket.sol";
import "../contracts/core/ChallengeSystem.sol";
import "../contracts/core/ReputationSystem.sol";
import "../contracts/utils/StakingManager.sol";
import "../contracts/tokens/NFTManager.sol";
import "../contracts/utils/ZKVerifier.sol";

contract DeployScript is Script {
    function run() external {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        address deployer = vm.addr(deployerPrivateKey);
        
        vm.startBroadcast(deployerPrivateKey);
        
        // 1. 部署DexpertToken
        DexpertToken dexpertToken = new DexpertToken();
        dexpertToken.initialize("Dexpert Token", "DXPT", deployer);
        
        // 2. 部署StakingManager
        StakingManager stakingManager = new StakingManager();
        stakingManager.initialize(address(dexpertToken), deployer);
        
        // 3. 部署ReputationSystem
        ReputationSystem reputationSystem = new ReputationSystem();
        reputationSystem.initialize(deployer);
        
        // 4. 部署ZKVerifier
        ZKVerifier zkVerifier = new ZKVerifier();
        
        // 5. 部署ExpertRegistry
        ExpertRegistry expertRegistry = new ExpertRegistry();
        expertRegistry.initialize(
            address(stakingManager),
            address(reputationSystem),
            address(zkVerifier),
            deployer
        );
        
        // 6. 部署NFTManager
        NFTManager nftManager = new NFTManager();
        nftManager.initialize("Dexpert Access NFT", "DXNFT", deployer);
        
        // 7. 部署DatasetMarket
        DatasetMarket datasetMarket = new DatasetMarket();
        datasetMarket.initialize(
            address(dexpertToken),
            address(expertRegistry),
            address(nftManager),
            deployer, // fee recipient
            300, // 3% platform fee
            deployer
        );
        
        // 8. 部署ChallengeSystem
        ChallengeSystem challengeSystem = new ChallengeSystem();
        challengeSystem.initialize(
            address(expertRegistry),
            address(datasetMarket),
            address(stakingManager),
            address(dexpertToken),
            deployer
        );
        
        // 配置权限
        dexpertToken.grantRole(dexpertToken.MINTER_ROLE(), address(stakingManager));
        nftManager.grantRole(nftManager.MINTER_ROLE(), address(datasetMarket));
        nftManager.grantRole(nftManager.MINTER_ROLE(), address(reputationSystem));
        
        // 设置质押要求
        expertRegistry.updateStakingRequirement(
            address(dexpertToken),
            1000 * 10**18, // 1000 DXPT
            30 * 24 * 60 * 60 // 30天
        );
        
        vm.stopBroadcast();
        
        // 输出部署地址
        console.log("=== Deployment Addresses ===");
        console.log("DexpertToken:", address(dexpertToken));
        console.log("StakingManager:", address(stakingManager));
        console.log("ReputationSystem:", address(reputationSystem));
        console.log("ZKVerifier:", address(zkVerifier));
        console.log("ExpertRegistry:", address(expertRegistry));
        console.log("NFTManager:", address(nftManager));
        console.log("DatasetMarket:", address(datasetMarket));
        console.log("ChallengeSystem:", address(challengeSystem));
    }
}
```

## 4. 测试用例示例

### 4.1 ExpertRegistry测试

```solidity
// test/ExpertRegistry.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "forge-std/Test.sol";
import "../contracts/core/ExpertRegistry.sol";
import "../contracts/tokens/DexpertToken.sol";
import "../contracts/utils/StakingManager.sol";
import "../contracts/core/ReputationSystem.sol";
import "../contracts/utils/ZKVerifier.sol";

contract ExpertRegistryTest is Test {
    ExpertRegistry public expertRegistry;
    DexpertToken public dexpertToken;
    StakingManager public stakingManager;
    ReputationSystem public reputationSystem;
    ZKVerifier public zkVerifier;
    
    address public admin = address(0x1);
    address public expert1 = address(0x2);
    address public expert2 = address(0x3);
    
    function setUp() public {
        vm.startPrank(admin);
        
        // 部署合约
        dexpertToken = new DexpertToken();
        dexpertToken.initialize("Dexpert Token", "DXPT", admin);
        
        stakingManager = new StakingManager();
        stakingManager.initialize(address(dexpertToken), admin);
        
        reputationSystem = new ReputationSystem();
        reputationSystem.initialize(admin);
        
        zkVerifier = new ZKVerifier();
        
        expertRegistry = new ExpertRegistry();
        expertRegistry.initialize(
            address(stakingManager),
            address(reputationSystem),
            address(zkVerifier),
            admin
        );
        
        // 设置权限
        dexpertToken.grantRole(dexpertToken.MINTER_ROLE(), address(stakingManager));
        
        // 设置质押要求
        expertRegistry.updateStakingRequirement(
            address(dexpertToken),
            1000 * 10**18,
            30 * 24 * 60 * 60
        );
        
        // 铸造代币给专家
        dexpertToken.mint(expert1, 10000 * 10**18);
        dexpertToken.mint(expert2, 10000 * 10**18);
        
        vm.stopPrank();
    }
    
    function testRegisterExpertByStaking() public {
        vm.startPrank(expert1);
        
        // 批准代币
        dexpertToken.approve(address(stakingManager), 1000 * 10**18);
        
        // 注册专家
        string[] memory domains = new string[](2);
        domains[0] = "AI";
        domains[1] = "Blockchain";
        
        expertRegistry.registerExpertByStaking(
            address(dexpertToken),
            1000 * 10**18,
            domains
        );
        
        vm.stopPrank();
        
        // 验证注册成功
        assertTrue(expertRegistry.isValidExpert(expert1));
        
        ExpertRegistry.ExpertInfo memory info = expertRegistry.getExpertInfo(expert1);
        assertEq(info.expertAddress, expert1);
        assertEq(uint(info.status), uint(ExpertRegistry.ExpertStatus.Active));
        assertEq(uint(info.certType), uint(ExpertRegistry.CertificationType.Staking));
        assertEq(info.stakedAmount, 1000 * 10**18);
    }
    
    function testRegisterExpertByZKProof() public {
        vm.startPrank(expert2);
        
        bytes32 zkCommitment = keccak256("test_commitment");
        bytes memory zkProof = "test_proof";
        
        string[] memory domains = new string[](1);
        domains[0] = "Data Science";
        
        // 模拟ZK验证成功
        vm.mockCall(
            address(zkVerifier),
            abi.encodeWithSelector(IZKVerifier.verifyProof.selector, zkCommitment, zkProof),
            abi.encode(true)
        );
        
        expertRegistry.registerExpertByZKProof(zkCommitment, zkProof, domains);
        
        vm.stopPrank();
        
        // 验证注册成功
        assertTrue(expertRegistry.isValidExpert(expert2));
        
        ExpertRegistry.ExpertInfo memory info = expertRegistry.getExpertInfo(expert2);
        assertEq(info.zkCommitment, zkCommitment);
        assertEq(uint(info.certType), uint(ExpertRegistry.CertificationType.ZKProof));
    }
    
    function testFailRegisterExpertTwice() public {
        vm.startPrank(expert1);
        
        dexpertToken.approve(address(stakingManager), 2000 * 10**18);
        
        string[] memory domains = new string[](1);
        domains[0] = "AI";
        
        // 第一次注册
        expertRegistry.registerExpertByStaking(
            address(dexpertToken),
            1000 * 10**18,
            domains
        );
        
        // 第二次注册应该失败
        expertRegistry.registerExpertByStaking(
            address(dexpertToken),
            1000 * 10**18,
            domains
        );
        
        vm.stopPrank();
    }
    
    function testUpdateExpertStatus() public {
        // 先注册专家
        vm.startPrank(expert1);
        dexpertToken.approve(address(stakingManager), 1000 * 10**18);
        
        string[] memory domains = new string[](1);
        domains[0] = "AI";
        
        expertRegistry.registerExpertByStaking(
            address(dexpertToken),
            1000 * 10**18,
            domains
        );
        vm.stopPrank();
        
        // 管理员更新状态
        vm.prank(admin);
        expertRegistry.updateExpertStatus(
            expert1,
            ExpertRegistry.ExpertStatus.Suspended
        );
        
        // 验证状态更新
        ExpertRegistry.ExpertInfo memory info = expertRegistry.getExpertInfo(expert1);
        assertEq(uint(info.status), uint(ExpertRegistry.ExpertStatus.Suspended));
        
        // 验证专家不再有效
        assertFalse(expertRegistry.isValidExpert(expert1));
    }
}
```

### 4.2 DatasetMarket测试

```solidity
// test/DatasetMarket.t.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "forge-std/Test.sol";
import "../contracts/core/DatasetMarket.sol";
import "../contracts/tokens/DexpertToken.sol";
import "../contracts/core/ExpertRegistry.sol";
import "../contracts/tokens/NFTManager.sol";

contract DatasetMarketTest is Test {
    DatasetMarket public datasetMarket;
    DexpertToken public dexpertToken;
    ExpertRegistry public expertRegistry;
    NFTManager public nftManager;
    
    address public admin = address(0x1);
    address public expert = address(0x2);
    address public buyer = address(0x3);
    address public feeRecipient = address(0x4);
    
    function setUp() public {
        vm.startPrank(admin);
        
        // 部署合约
        dexpertToken = new DexpertToken();
        dexpertToken.initialize("Dexpert Token", "DXPT", admin);
        
        expertRegistry = new ExpertRegistry();
        // 简化初始化，实际测试中需要完整的依赖
        
        nftManager = new NFTManager();
        nftManager.initialize("Dexpert NFT", "DXNFT", admin);
        
        datasetMarket = new DatasetMarket();
        datasetMarket.initialize(
            address(dexpertToken),
            address(expertRegistry),
            address(nftManager),
            feeRecipient,
            300, // 3% fee
            admin
        );
        
        // 设置权限
        nftManager.grantRole(nftManager.MINTER_ROLE(), address(datasetMarket));
        
        // 铸造代币
        dexpertToken.mint(buyer, 10000 * 10**18);
        
        vm.stopPrank();
        
        // 模拟专家注册
        vm.mockCall(
            address(expertRegistry),
            abi.encodeWithSelector(IExpertRegistry.isValidExpert.selector, expert),
            abi.encode(true)
        );
    }
    
    function testListDataset() public {
        vm.prank(expert);
        
        string[] memory tags = new string[](2);
        tags[0] = "machine-learning";
        tags[1] = "computer-vision";
        
        uint256 datasetId = datasetMarket.listDataset(
            "ipfs://metadata",
            "ipfs://data",
            100 * 10**18,
            tags,
            "AI"
        );
        
        assertEq(datasetId, 1);
        
        DatasetMarket.DatasetInfo memory info = datasetMarket.getDatasetInfo(datasetId);
        assertEq(info.owner, expert);
        assertEq(info.price, 100 * 10**18);
        assertTrue(info.isActive);
        assertEq(info.category, "AI");
    }
    
    function testPurchaseDataset() public {
        // 先上架数据集
        vm.prank(expert);
        string[] memory tags = new string[](1);
        tags[0] = "test";
        
        uint256 datasetId = datasetMarket.listDataset(
            "ipfs://metadata",
            "ipfs://data",
            100 * 10**18,
            tags,
            "AI"
        );
        
        // 购买数据集
        vm.startPrank(buyer);
        dexpertToken.approve(address(datasetMarket), 100 * 10**18);
        datasetMarket.purchaseDataset(datasetId);
        vm.stopPrank();
        
        // 验证购买成功
        assertTrue(datasetMarket.hasAccess(buyer, datasetId));
        
        DatasetMarket.DatasetInfo memory info = datasetMarket.getDatasetInfo(datasetId);
        assertEq(info.totalSales, 1);
        
        // 验证费用分配
        uint256 platformFee = (100 * 10**18 * 300) / 10000; // 3%
        uint256 ownerAmount = 100 * 10**18 - platformFee;
        
        assertEq(dexpertToken.balanceOf(expert), ownerAmount);
        assertEq(dexpertToken.balanceOf(feeRecipient), platformFee);
    }
}
```

## 5. 配置文件

### 5.1 Hardhat配置

```javascript
// hardhat.config.js
require("@nomicfoundation/hardhat-toolbox");
require("@openzeppelin/hardhat-upgrades");
require("hardhat-gas-reporter");
require("solidity-coverage");
require("dotenv").config();

module.exports = {
    solidity: {
        version: "0.8.19",
        settings: {
            optimizer: {
                enabled: true,
                runs: 200
            }
        }
    },
    networks: {
        hardhat: {
            chainId: 31337
        },
        sepolia: {
            url: process.env.SEPOLIA_URL || "",
            accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : []
        },
        mainnet: {
            url: process.env.MAINNET_URL || "",
            accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : []
        },
        polygon: {
            url: process.env.POLYGON_URL || "",
            accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : []
        }
    },
    gasReporter: {
        enabled: process.env.REPORT_GAS !== undefined,
        currency: "USD"
    },
    etherscan: {
        apiKey: {
            sepolia: process.env.ETHERSCAN_API_KEY,
            mainnet: process.env.ETHERSCAN_API_KEY,
            polygon: process.env.POLYGONSCAN_API_KEY
        }
    }
};
```

### 5.2 Foundry配置

```toml
# foundry.toml
[profile.default]
src = "contracts"
out = "out"
libs = ["lib"]
remappings = [
    "@openzeppelin/contracts/=lib/openzeppelin-contracts/contracts/",
    "@openzeppelin/contracts-upgradeable/=lib/openzeppelin-contracts-upgradeable/contracts/"
]

[profile.default.optimizer]
enabled = true
runs = 200

[profile.ci]
fuzz = { runs = 10_000 }
invariant = { runs = 1_000 }

[fmt]
bracket_spacing = true
int_types = "long"
line_length = 120
multiline_func_header = "all"
number_underscore = "thousands"
quote_style = "double"
tab_width = 4
wrap_comments = true

[rpc_endpoints]
sepolia = "${SEPOLIA_RPC_URL}"
mainnet = "${MAINNET_RPC_URL}"
polygon = "${POLYGON_RPC_URL}"

[etherscan]
sepolia = { key = "${ETHERSCAN_API_KEY}" }
mainnet = { key = "${ETHERSCAN_API_KEY}" }
polygon = { key = "${POLYGONSCAN_API_KEY}" }
```

### 5.3 环境变量配置

```bash
# .env.example
# 网络RPC URLs
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_PROJECT_ID
MAINNET_RPC_URL=https://mainnet.infura.io/v3/YOUR_PROJECT_ID
POLYGON_RPC_URL=https://polygon-rpc.com

# 私钥 (不要提交到版本控制)
PRIVATE_KEY=your_private_key_here

# API Keys
ETHERSCAN_API_KEY=your_etherscan_api_key
POLYGONSCAN_API_KEY=your_polygonscan_api_key
INFURA_PROJECT_ID=your_infura_project_id

# Gas报告
REPORT_GAS=true
COINMARKETCAP_API_KEY=your_coinmarketcap_api_key

# 其他配置
FORK_MAINNET=false
FORK_BLOCK_NUMBER=18000000
```

## 6. 部署验证脚本

```javascript
// scripts/verify.js
const { ethers } = require("hardhat");
const fs = require('fs');

async function main() {
    const networkName = hre.network.name;
    const deploymentPath = `deployments/${networkName}.json`;
    
    if (!fs.existsSync(deploymentPath)) {
        console.error(`Deployment file not found: ${deploymentPath}`);
        return;
    }
    
    const deployment = JSON.parse(fs.readFileSync(deploymentPath, 'utf8'));
    const contracts = deployment.contracts;
    
    console.log(`Verifying contracts on ${networkName}...`);
    
    // 验证每个合约
    for (const [name, address] of Object.entries(contracts)) {
        try {
            console.log(`Verifying ${name} at ${address}...`);
            
            await hre.run("verify:verify", {
                address: address,
                constructorArguments: getConstructorArgs(name)
            });
            
            console.log(`✅ ${name} verified successfully`);
        } catch (error) {
            console.error(`❌ Failed to verify ${name}:`, error.message);
        }
    }
}

function getConstructorArgs(contractName) {
    // 根据合约名称返回构造函数参数
    switch (contractName) {
        case 'ZKVerifier':
            return [];
        default:
            return []; // 代理合约通常没有构造函数参数
    }
}

main()
    .then(() => process.exit(0))
    .catch((error) => {
        console.error(error);
        process.exit(1);
    });
```

这个实现文档提供了Dexpert项目智能合约的完整代码实现，包括核心合约、测试用例、部署脚本和配置文件，为项目的智能合约开发提供了详细的技术指导。