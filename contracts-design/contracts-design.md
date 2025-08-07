# Dexpert 智能合约设计文档

## 1. 智能合约架构概览

### 1.1 合约体系结构
```
┌─────────────────────────────────────────────────────────────┐
│                    治理层 (Governance)                      │
├─────────────────────────────────────────────────────────────┤
│  DexpertDAO  │  ProposalManager  │  VotingSystem           │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    核心业务层 (Core)                        │
├─────────────────────────────────────────────────────────────┤
│ ExpertRegistry │ DatasetMarket │ ReputationSystem          │
│ ChallengeSystem│ StakingManager│ RewardDistributor         │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    基础设施层 (Infrastructure)              │
├─────────────────────────────────────────────────────────────┤
│ DexpertToken │ NFTManager │ AccessControl │ PriceOracle    │
│ ZKVerifier   │ Treasury   │ EventLogger   │ Upgradeability │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 合约依赖关系
- **ExpertRegistry**: 依赖 StakingManager, ZKVerifier, ReputationSystem
- **DatasetMarket**: 依赖 ExpertRegistry, DexpertToken, NFTManager
- **ChallengeSystem**: 依赖 ExpertRegistry, StakingManager, ReputationSystem
- **ReputationSystem**: 依赖 NFTManager, RewardDistributor
- **StakingManager**: 依赖 DexpertToken, Treasury

## 2. 核心智能合约设计

### 2.1 DexpertToken (ERC-20)

#### 2.1.1 合约功能
- 平台治理代币
- 质押奖励分发
- 交易手续费支付
- 专家服务费支付

#### 2.1.2 合约接口
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";
import "@openzeppelin/contracts/security/Pausable.sol";

contract DexpertToken is ERC20, AccessControl, Pausable {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    bytes32 public constant BURNER_ROLE = keccak256("BURNER_ROLE");
    bytes32 public constant PAUSER_ROLE = keccak256("PAUSER_ROLE");
    
    uint256 public constant MAX_SUPPLY = 1_000_000_000 * 10**18; // 10亿代币
    uint256 public constant INITIAL_SUPPLY = 100_000_000 * 10**18; // 1亿初始供应
    
    mapping(address => bool) public blacklisted;
    
    event TokensMinted(address indexed to, uint256 amount);
    event TokensBurned(address indexed from, uint256 amount);
    event AddressBlacklisted(address indexed account);
    event AddressWhitelisted(address indexed account);
    
    constructor() ERC20("Dexpert Token", "DXT") {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
        _grantRole(MINTER_ROLE, msg.sender);
        _grantRole(BURNER_ROLE, msg.sender);
        _grantRole(PAUSER_ROLE, msg.sender);
        
        _mint(msg.sender, INITIAL_SUPPLY);
    }
    
    function mint(address to, uint256 amount) external onlyRole(MINTER_ROLE) {
        require(totalSupply() + amount <= MAX_SUPPLY, "Exceeds max supply");
        _mint(to, amount);
        emit TokensMinted(to, amount);
    }
    
    function burn(uint256 amount) external {
        _burn(msg.sender, amount);
        emit TokensBurned(msg.sender, amount);
    }
    
    function burnFrom(address account, uint256 amount) external onlyRole(BURNER_ROLE) {
        _burn(account, amount);
        emit TokensBurned(account, amount);
    }
    
    function blacklistAddress(address account) external onlyRole(DEFAULT_ADMIN_ROLE) {
        blacklisted[account] = true;
        emit AddressBlacklisted(account);
    }
    
    function whitelistAddress(address account) external onlyRole(DEFAULT_ADMIN_ROLE) {
        blacklisted[account] = false;
        emit AddressWhitelisted(account);
    }
    
    function pause() external onlyRole(PAUSER_ROLE) {
        _pause();
    }
    
    function unpause() external onlyRole(PAUSER_ROLE) {
        _unpause();
    }
    
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 amount
    ) internal override whenNotPaused {
        require(!blacklisted[from] && !blacklisted[to], "Address blacklisted");
        super._beforeTokenTransfer(from, to, amount);
    }
}
```

### 2.2 ExpertRegistry (专家注册系统)

#### 2.2.1 合约功能
- 专家注册和认证
- 质押管理
- ZK身份验证
- 专家状态管理

#### 2.2.2 数据结构
```solidity
enum ExpertStatus {
    Pending,     // 待审核
    Active,      // 活跃
    Suspended,   // 暂停
    Slashed,     // 被惩罚
    Retired      // 退休
}

enum CertificationType {
    Staking,     // 质押认证
    Invitation,  // 邀请认证
    ZKProof      // ZK证明认证
}

struct Expert {
    address expertAddress;
    bytes32 zkCommitment;        // ZK身份承诺
    uint256 stakedAmount;        // 质押金额
    uint256 reputationScore;     // 声誉分数
    ExpertStatus status;
    CertificationType certType;
    string[] domains;            // 专业领域
    uint256 registrationTime;
    uint256 lastActiveTime;
    mapping(bytes32 => bool) verifiedCertificates; // 已验证证书
}

struct StakingRequirement {
    address token;               // 质押代币地址
    uint256 minAmount;          // 最小质押金额
    uint256 lockPeriod;         // 锁定期
    bool isActive;              // 是否激活
}
```

#### 2.2.3 合约接口
```solidity
contract ExpertRegistry is AccessControl, ReentrancyGuard, Pausable {
    using SafeERC20 for IERC20;
    
    bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
    bytes32 public constant VERIFIER_ROLE = keccak256("VERIFIER_ROLE");
    
    mapping(address => Expert) public experts;
    mapping(bytes32 => address) public zkCommitmentToExpert;
    mapping(address => StakingRequirement) public stakingRequirements;
    
    IZKVerifier public zkVerifier;
    IStakingManager public stakingManager;
    IReputationSystem public reputationSystem;
    
    event ExpertRegistered(address indexed expert, CertificationType certType);
    event ExpertStatusChanged(address indexed expert, ExpertStatus newStatus);
    event StakingRequirementUpdated(address indexed token, uint256 minAmount);
    event ZKProofVerified(address indexed expert, bytes32 commitment);
    
    // 质押方式注册专家
    function registerExpertByStaking(
        address token,
        uint256 amount,
        string[] calldata domains
    ) external nonReentrant whenNotPaused {
        require(stakingRequirements[token].isActive, "Token not supported");
        require(amount >= stakingRequirements[token].minAmount, "Insufficient stake");
        require(experts[msg.sender].expertAddress == address(0), "Already registered");
        
        // 转移质押代币
        IERC20(token).safeTransferFrom(msg.sender, address(stakingManager), amount);
        
        // 注册专家
        experts[msg.sender] = Expert({
            expertAddress: msg.sender,
            zkCommitment: bytes32(0),
            stakedAmount: amount,
            reputationScore: 1000, // 初始声誉分数
            status: ExpertStatus.Active,
            certType: CertificationType.Staking,
            domains: domains,
            registrationTime: block.timestamp,
            lastActiveTime: block.timestamp
        });
        
        stakingManager.stake(msg.sender, token, amount);
        
        emit ExpertRegistered(msg.sender, CertificationType.Staking);
    }
    
    // ZK证明方式注册专家
    function registerExpertByZKProof(
        bytes32 zkCommitment,
        bytes calldata zkProof,
        string[] calldata domains
    ) external nonReentrant whenNotPaused {
        require(experts[msg.sender].expertAddress == address(0), "Already registered");
        require(zkCommitmentToExpert[zkCommitment] == address(0), "Commitment already used");
        
        // 验证ZK证明
        require(zkVerifier.verifyExpertProof(zkCommitment, zkProof), "Invalid ZK proof");
        
        experts[msg.sender] = Expert({
            expertAddress: msg.sender,
            zkCommitment: zkCommitment,
            stakedAmount: 0,
            reputationScore: 800, // ZK认证初始分数较低
            status: ExpertStatus.Active,
            certType: CertificationType.ZKProof,
            domains: domains,
            registrationTime: block.timestamp,
            lastActiveTime: block.timestamp
        });
        
        zkCommitmentToExpert[zkCommitment] = msg.sender;
        
        emit ExpertRegistered(msg.sender, CertificationType.ZKProof);
        emit ZKProofVerified(msg.sender, zkCommitment);
    }
    
    // 邀请方式注册专家
    function registerExpertByInvitation(
        address expertAddress,
        bytes32 invitationCode,
        string[] calldata domains
    ) external onlyRole(ADMIN_ROLE) {
        require(experts[expertAddress].expertAddress == address(0), "Already registered");
        
        experts[expertAddress] = Expert({
            expertAddress: expertAddress,
            zkCommitment: bytes32(0),
            stakedAmount: 0,
            reputationScore: 1200, // 邀请专家初始分数较高
            status: ExpertStatus.Active,
            certType: CertificationType.Invitation,
            domains: domains,
            registrationTime: block.timestamp,
            lastActiveTime: block.timestamp
        });
        
        emit ExpertRegistered(expertAddress, CertificationType.Invitation);
    }
    
    // 更新专家状态
    function updateExpertStatus(
        address expertAddress,
        ExpertStatus newStatus
    ) external onlyRole(ADMIN_ROLE) {
        require(experts[expertAddress].expertAddress != address(0), "Expert not found");
        
        experts[expertAddress].status = newStatus;
        emit ExpertStatusChanged(expertAddress, newStatus);
    }
    
    // 检查专家是否有效
    function isValidExpert(address expertAddress) external view returns (bool) {
        Expert storage expert = experts[expertAddress];
        return expert.expertAddress != address(0) && expert.status == ExpertStatus.Active;
    }
    
    // 获取专家信息
    function getExpertInfo(address expertAddress) external view returns (
        bytes32 zkCommitment,
        uint256 stakedAmount,
        uint256 reputationScore,
        ExpertStatus status,
        CertificationType certType,
        string[] memory domains
    ) {
        Expert storage expert = experts[expertAddress];
        return (
            expert.zkCommitment,
            expert.stakedAmount,
            expert.reputationScore,
            expert.status,
            expert.certType,
            expert.domains
        );
    }
}
```

### 2.3 DatasetMarket (数据集交易市场)

#### 2.3.1 合约功能
- 数据集上架和管理
- 数据集购买和权限管理
- NFT权限证书发放
- 交易手续费管理

#### 2.3.2 数据结构
```solidity
struct Dataset {
    uint256 datasetId;
    address owner;
    string metadataURI;          // IPFS元数据URI
    string dataURI;              // 数据存储URI
    uint256 price;               // 价格(DXT)
    uint256 totalSales;
    uint256 averageRating;
    uint256 ratingCount;
    bool isActive;
    uint256 createdAt;
    mapping(address => bool) purchasers; // 购买者列表
}

struct Purchase {
    uint256 purchaseId;
    uint256 datasetId;
    address buyer;
    uint256 price;
    uint256 timestamp;
    uint256 accessTokenId;       // NFT访问令牌ID
}
```

#### 2.3.3 合约接口
```solidity
contract DatasetMarket is AccessControl, ReentrancyGuard, Pausable {
    using SafeERC20 for IERC20;
    using Counters for Counters.Counter;
    
    Counters.Counter private _datasetIds;
    Counters.Counter private _purchaseIds;
    
    mapping(uint256 => Dataset) public datasets;
    mapping(uint256 => Purchase) public purchases;
    mapping(address => uint256[]) public userDatasets;
    mapping(address => uint256[]) public userPurchases;
    
    IERC20 public dexpertToken;
    INFTManager public nftManager;
    IExpertRegistry public expertRegistry;
    ITreasury public treasury;
    
    uint256 public platformFeeRate = 300; // 3%
    uint256 public constant FEE_DENOMINATOR = 10000;
    
    event DatasetListed(uint256 indexed datasetId, address indexed owner, uint256 price);
    event DatasetPurchased(uint256 indexed datasetId, address indexed buyer, uint256 price);
    event DatasetRated(uint256 indexed datasetId, address indexed rater, uint256 rating);
    event PlatformFeeUpdated(uint256 newFeeRate);
    
    // 上架数据集
    function listDataset(
        string calldata metadataURI,
        string calldata dataURI,
        uint256 price
    ) external nonReentrant whenNotPaused returns (uint256) {
        require(bytes(metadataURI).length > 0, "Invalid metadata URI");
        require(bytes(dataURI).length > 0, "Invalid data URI");
        require(price > 0, "Price must be greater than 0");
        
        _datasetIds.increment();
        uint256 datasetId = _datasetIds.current();
        
        datasets[datasetId] = Dataset({
            datasetId: datasetId,
            owner: msg.sender,
            metadataURI: metadataURI,
            dataURI: dataURI,
            price: price,
            totalSales: 0,
            averageRating: 0,
            ratingCount: 0,
            isActive: true,
            createdAt: block.timestamp
        });
        
        userDatasets[msg.sender].push(datasetId);
        
        emit DatasetListed(datasetId, msg.sender, price);
        return datasetId;
    }
    
    // 购买数据集
    function purchaseDataset(uint256 datasetId) external nonReentrant whenNotPaused {
        Dataset storage dataset = datasets[datasetId];
        require(dataset.isActive, "Dataset not active");
        require(dataset.owner != msg.sender, "Cannot purchase own dataset");
        require(!dataset.purchasers[msg.sender], "Already purchased");
        
        uint256 price = dataset.price;
        uint256 platformFee = (price * platformFeeRate) / FEE_DENOMINATOR;
        uint256 ownerAmount = price - platformFee;
        
        // 转移代币
        dexpertToken.safeTransferFrom(msg.sender, dataset.owner, ownerAmount);
        dexpertToken.safeTransferFrom(msg.sender, address(treasury), platformFee);
        
        // 铸造NFT访问令牌
        uint256 accessTokenId = nftManager.mintAccessToken(msg.sender, datasetId);
        
        // 记录购买
        _purchaseIds.increment();
        uint256 purchaseId = _purchaseIds.current();
        
        purchases[purchaseId] = Purchase({
            purchaseId: purchaseId,
            datasetId: datasetId,
            buyer: msg.sender,
            price: price,
            timestamp: block.timestamp,
            accessTokenId: accessTokenId
        });
        
        dataset.purchasers[msg.sender] = true;
        dataset.totalSales++;
        userPurchases[msg.sender].push(purchaseId);
        
        emit DatasetPurchased(datasetId, msg.sender, price);
    }
    
    // 专家评分数据集
    function rateDataset(
        uint256 datasetId,
        uint256 rating
    ) external nonReentrant {
        require(expertRegistry.isValidExpert(msg.sender), "Not a valid expert");
        require(rating >= 1 && rating <= 5, "Rating must be between 1 and 5");
        require(datasets[datasetId].isActive, "Dataset not active");
        
        Dataset storage dataset = datasets[datasetId];
        
        // 更新平均评分
        uint256 totalRating = dataset.averageRating * dataset.ratingCount + rating;
        dataset.ratingCount++;
        dataset.averageRating = totalRating / dataset.ratingCount;
        
        emit DatasetRated(datasetId, msg.sender, rating);
    }
    
    // 检查访问权限
    function hasAccess(address user, uint256 datasetId) external view returns (bool) {
        Dataset storage dataset = datasets[datasetId];
        return dataset.owner == user || dataset.purchasers[user];
    }
    
    // 获取数据集信息
    function getDatasetInfo(uint256 datasetId) external view returns (
        address owner,
        string memory metadataURI,
        uint256 price,
        uint256 totalSales,
        uint256 averageRating,
        bool isActive
    ) {
        Dataset storage dataset = datasets[datasetId];
        return (
            dataset.owner,
            dataset.metadataURI,
            dataset.price,
            dataset.totalSales,
            dataset.averageRating,
            dataset.isActive
        );
    }
}
```

### 2.4 ChallengeSystem (挑战系统)

#### 2.4.1 合约功能
- 发起挑战
- 挑战仲裁
- Slash惩罚机制
- 争议解决

#### 2.4.2 数据结构
```solidity
enum ChallengeStatus {
    Pending,     // 待处理
    InProgress,  // 进行中
    Resolved,    // 已解决
    Rejected     // 已拒绝
}

enum ChallengeResult {
    None,        // 未决定
    Upheld,      // 挑战成功
    Dismissed    // 挑战失败
}

struct Challenge {
    uint256 challengeId;
    address challenger;
    address challengedExpert;
    uint256 targetDatasetId;
    string reason;
    bytes evidence;
    uint256 stake;               // 挑战者质押
    ChallengeStatus status;
    ChallengeResult result;
    uint256 createdAt;
    uint256 resolvedAt;
    address[] arbitrators;       // 仲裁者列表
    mapping(address => bool) votes; // 仲裁投票
    uint256 upvotes;
    uint256 downvotes;
}
```

#### 2.4.3 合约接口
```solidity
contract ChallengeSystem is AccessControl, ReentrancyGuard {
    using Counters for Counters.Counter;
    
    Counters.Counter private _challengeIds;
    
    mapping(uint256 => Challenge) public challenges;
    mapping(address => uint256[]) public userChallenges;
    
    IExpertRegistry public expertRegistry;
    IStakingManager public stakingManager;
    IReputationSystem public reputationSystem;
    IERC20 public dexpertToken;
    
    uint256 public challengeStakeAmount = 1000 * 10**18; // 1000 DXT
    uint256 public arbitrationPeriod = 7 days;
    uint256 public slashPercentage = 1000; // 10%
    
    event ChallengeCreated(uint256 indexed challengeId, address indexed challenger, address indexed expert);
    event ChallengeResolved(uint256 indexed challengeId, ChallengeResult result);
    event ArbitratorVoted(uint256 indexed challengeId, address indexed arbitrator, bool vote);
    event ExpertSlashed(address indexed expert, uint256 amount);
    
    // 发起挑战
    function createChallenge(
        address challengedExpert,
        uint256 targetDatasetId,
        string calldata reason,
        bytes calldata evidence
    ) external nonReentrant returns (uint256) {
        require(expertRegistry.isValidExpert(challengedExpert), "Invalid expert");
        require(bytes(reason).length > 0, "Reason required");
        
        // 质押挑战保证金
        dexpertToken.safeTransferFrom(msg.sender, address(this), challengeStakeAmount);
        
        _challengeIds.increment();
        uint256 challengeId = _challengeIds.current();
        
        challenges[challengeId] = Challenge({
            challengeId: challengeId,
            challenger: msg.sender,
            challengedExpert: challengedExpert,
            targetDatasetId: targetDatasetId,
            reason: reason,
            evidence: evidence,
            stake: challengeStakeAmount,
            status: ChallengeStatus.Pending,
            result: ChallengeResult.None,
            createdAt: block.timestamp,
            resolvedAt: 0,
            arbitrators: new address[](0),
            upvotes: 0,
            downvotes: 0
        });
        
        userChallenges[msg.sender].push(challengeId);
        
        emit ChallengeCreated(challengeId, msg.sender, challengedExpert);
        return challengeId;
    }
    
    // 仲裁者投票
    function vote(
        uint256 challengeId,
        bool support
    ) external {
        require(expertRegistry.isValidExpert(msg.sender), "Not a valid expert");
        
        Challenge storage challenge = challenges[challengeId];
        require(challenge.status == ChallengeStatus.InProgress, "Challenge not in progress");
        require(!challenge.votes[msg.sender], "Already voted");
        require(block.timestamp < challenge.createdAt + arbitrationPeriod, "Voting period ended");
        
        challenge.votes[msg.sender] = true;
        challenge.arbitrators.push(msg.sender);
        
        if (support) {
            challenge.upvotes++;
        } else {
            challenge.downvotes++;
        }
        
        emit ArbitratorVoted(challengeId, msg.sender, support);
        
        // 检查是否可以解决挑战
        _tryResolveChallenge(challengeId);
    }
    
    // 解决挑战
    function _tryResolveChallenge(uint256 challengeId) internal {
        Challenge storage challenge = challenges[challengeId];
        
        uint256 totalVotes = challenge.upvotes + challenge.downvotes;
        if (totalVotes >= 5) { // 至少5个仲裁者投票
            if (challenge.upvotes > challenge.downvotes) {
                // 挑战成功
                challenge.result = ChallengeResult.Upheld;
                _executeSlash(challenge.challengedExpert);
                
                // 返还挑战者质押并给予奖励
                dexpertToken.safeTransfer(challenge.challenger, challenge.stake * 2);
            } else {
                // 挑战失败
                challenge.result = ChallengeResult.Dismissed;
                
                // 挑战者失去质押
                dexpertToken.safeTransfer(challenge.challengedExpert, challenge.stake);
            }
            
            challenge.status = ChallengeStatus.Resolved;
            challenge.resolvedAt = block.timestamp;
            
            emit ChallengeResolved(challengeId, challenge.result);
        }
    }
    
    // 执行Slash惩罚
    function _executeSlash(address expert) internal {
        (, uint256 stakedAmount, , , ,) = expertRegistry.getExpertInfo(expert);
        
        if (stakedAmount > 0) {
            uint256 slashAmount = (stakedAmount * slashPercentage) / 10000;
            stakingManager.slash(expert, slashAmount);
            
            emit ExpertSlashed(expert, slashAmount);
        }
        
        // 降低声誉分数
        reputationSystem.penalizeExpert(expert, 200);
    }
}
```

### 2.5 ReputationSystem (声誉系统)

#### 2.5.1 合约功能
- 声誉分数计算
- NFT奖励发放
- 等级管理
- 激励分发

#### 2.5.2 数据结构
```solidity
enum ReputationTier {
    Bronze,   // 铜牌 (0-999)
    Silver,   // 银牌 (1000-1999)
    Gold,     // 金牌 (2000-2999)
    Platinum, // 白金 (3000-3999)
    Diamond   // 钻石 (4000+)
}

struct ReputationRecord {
    uint256 score;
    ReputationTier tier;
    uint256 totalEvaluations;
    uint256 successfulEvaluations;
    uint256 lastUpdateTime;
    uint256[] nftTokenIds;       // 拥有的声誉NFT
}
```

#### 2.5.3 合约接口
```solidity
contract ReputationSystem is AccessControl, ReentrancyGuard {
    mapping(address => ReputationRecord) public reputations;
    mapping(ReputationTier => uint256) public tierThresholds;
    mapping(ReputationTier => uint256) public tierRewards;
    
    IExpertRegistry public expertRegistry;
    INFTManager public nftManager;
    IRewardDistributor public rewardDistributor;
    
    event ReputationUpdated(address indexed expert, uint256 newScore, ReputationTier newTier);
    event NFTRewardMinted(address indexed expert, uint256 tokenId, ReputationTier tier);
    
    constructor() {
        _setupRole(DEFAULT_ADMIN_ROLE, msg.sender);
        
        // 设置等级阈值
        tierThresholds[ReputationTier.Bronze] = 0;
        tierThresholds[ReputationTier.Silver] = 1000;
        tierThresholds[ReputationTier.Gold] = 2000;
        tierThresholds[ReputationTier.Platinum] = 3000;
        tierThresholds[ReputationTier.Diamond] = 4000;
        
        // 设置等级奖励
        tierRewards[ReputationTier.Bronze] = 100 * 10**18;
        tierRewards[ReputationTier.Silver] = 500 * 10**18;
        tierRewards[ReputationTier.Gold] = 1000 * 10**18;
        tierRewards[ReputationTier.Platinum] = 2000 * 10**18;
        tierRewards[ReputationTier.Diamond] = 5000 * 10**18;
    }
    
    // 更新声誉分数
    function updateReputation(
        address expert,
        int256 scoreChange,
        bool isSuccessful
    ) external onlyRole(DEFAULT_ADMIN_ROLE) {
        require(expertRegistry.isValidExpert(expert), "Invalid expert");
        
        ReputationRecord storage record = reputations[expert];
        
        // 更新分数
        if (scoreChange > 0) {
            record.score += uint256(scoreChange);
        } else if (scoreChange < 0) {
            uint256 decrease = uint256(-scoreChange);
            if (record.score > decrease) {
                record.score -= decrease;
            } else {
                record.score = 0;
            }
        }
        
        // 更新统计
        record.totalEvaluations++;
        if (isSuccessful) {
            record.successfulEvaluations++;
        }
        
        // 检查等级提升
        ReputationTier oldTier = record.tier;
        ReputationTier newTier = _calculateTier(record.score);
        
        if (newTier > oldTier) {
            record.tier = newTier;
            _mintTierNFT(expert, newTier);
            _distributeReward(expert, newTier);
        }
        
        record.lastUpdateTime = block.timestamp;
        
        emit ReputationUpdated(expert, record.score, newTier);
    }
    
    // 计算等级
    function _calculateTier(uint256 score) internal view returns (ReputationTier) {
        if (score >= tierThresholds[ReputationTier.Diamond]) {
            return ReputationTier.Diamond;
        } else if (score >= tierThresholds[ReputationTier.Platinum]) {
            return ReputationTier.Platinum;
        } else if (score >= tierThresholds[ReputationTier.Gold]) {
            return ReputationTier.Gold;
        } else if (score >= tierThresholds[ReputationTier.Silver]) {
            return ReputationTier.Silver;
        } else {
            return ReputationTier.Bronze;
        }
    }
    
    // 铸造等级NFT
    function _mintTierNFT(address expert, ReputationTier tier) internal {
        uint256 tokenId = nftManager.mintReputationNFT(expert, tier);
        reputations[expert].nftTokenIds.push(tokenId);
        
        emit NFTRewardMinted(expert, tokenId, tier);
    }
    
    // 分发奖励
    function _distributeReward(address expert, ReputationTier tier) internal {
        uint256 rewardAmount = tierRewards[tier];
        rewardDistributor.distributeReward(expert, rewardAmount);
    }
    
    // 惩罚专家
    function penalizeExpert(address expert, uint256 penalty) external onlyRole(DEFAULT_ADMIN_ROLE) {
        ReputationRecord storage record = reputations[expert];
        
        if (record.score > penalty) {
            record.score -= penalty;
        } else {
            record.score = 0;
        }
        
        // 重新计算等级
        record.tier = _calculateTier(record.score);
        record.lastUpdateTime = block.timestamp;
        
        emit ReputationUpdated(expert, record.score, record.tier);
    }
}
```

## 3. 辅助合约设计

### 3.1 StakingManager (质押管理)

```solidity
contract StakingManager is AccessControl, ReentrancyGuard {
    struct StakeInfo {
        address token;
        uint256 amount;
        uint256 lockUntil;
        bool isSlashed;
    }
    
    mapping(address => StakeInfo[]) public stakes;
    mapping(address => mapping(address => uint256)) public totalStaked;
    
    event Staked(address indexed user, address indexed token, uint256 amount);
    event Unstaked(address indexed user, address indexed token, uint256 amount);
    event Slashed(address indexed user, uint256 amount);
    
    function stake(address user, address token, uint256 amount) external onlyRole(DEFAULT_ADMIN_ROLE) {
        stakes[user].push(StakeInfo({
            token: token,
            amount: amount,
            lockUntil: block.timestamp + 30 days,
            isSlashed: false
        }));
        
        totalStaked[user][token] += amount;
        emit Staked(user, token, amount);
    }
    
    function slash(address user, uint256 amount) external onlyRole(DEFAULT_ADMIN_ROLE) {
        // 实现slash逻辑
        emit Slashed(user, amount);
    }
}
```

### 3.2 NFTManager (NFT管理)

```solidity
contract NFTManager is ERC721, AccessControl {
    using Counters for Counters.Counter;
    
    Counters.Counter private _tokenIds;
    
    enum NFTType {
        AccessToken,     // 数据集访问令牌
        ReputationBadge, // 声誉徽章
        Achievement      // 成就NFT
    }
    
    struct NFTMetadata {
        NFTType nftType;
        uint256 associatedId; // 关联的数据集ID或等级
        uint256 mintTime;
        string metadataURI;
    }
    
    mapping(uint256 => NFTMetadata) public nftMetadata;
    
    function mintAccessToken(address to, uint256 datasetId) external onlyRole(DEFAULT_ADMIN_ROLE) returns (uint256) {
        _tokenIds.increment();
        uint256 tokenId = _tokenIds.current();
        
        _mint(to, tokenId);
        
        nftMetadata[tokenId] = NFTMetadata({
            nftType: NFTType.AccessToken,
            associatedId: datasetId,
            mintTime: block.timestamp,
            metadataURI: ""
        });
        
        return tokenId;
    }
    
    function mintReputationNFT(address to, ReputationTier tier) external onlyRole(DEFAULT_ADMIN_ROLE) returns (uint256) {
        _tokenIds.increment();
        uint256 tokenId = _tokenIds.current();
        
        _mint(to, tokenId);
        
        nftMetadata[tokenId] = NFTMetadata({
            nftType: NFTType.ReputationBadge,
            associatedId: uint256(tier),
            mintTime: block.timestamp,
            metadataURI: ""
        });
        
        return tokenId;
    }
}
```

## 4. 部署和升级策略

### 4.1 部署顺序
1. **基础设施合约**: DexpertToken, NFTManager, Treasury
2. **核心业务合约**: ExpertRegistry, StakingManager, ReputationSystem
3. **市场合约**: DatasetMarket, ChallengeSystem
4. **治理合约**: DexpertDAO, ProposalManager

### 4.2 升级机制
- 使用OpenZeppelin的代理模式
- 实现时间锁控制
- 多签钱包管理升级权限
- 社区治理参与重大升级决策

### 4.3 安全考虑
- 所有合约进行专业安全审计
- 实现紧急暂停机制
- 设置合理的权限控制
- 实现重入攻击防护
- 使用SafeMath防止溢出

## 5. 测试策略

### 5.1 单元测试
- 每个合约函数的单元测试
- 边界条件测试
- 异常情况测试

### 5.2 集成测试
- 合约间交互测试
- 完整业务流程测试
- 性能压力测试

### 5.3 安全测试
- 常见漏洞检测
- 模糊测试
- 形式化验证

这个智能合约设计涵盖了Dexpert项目的所有核心功能，包括专家认证、数据集交易、声誉系统、挑战机制等。每个合约都有明确的职责分工，通过接口进行交互，确保系统的模块化和可扩展性。