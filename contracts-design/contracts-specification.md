# Dexpert 智能合约技术规范

## 1. 合约接口规范

### 1.1 IDexpertToken (ERC-20代币接口)

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

interface IDexpertToken is IERC20 {
    // 扩展功能
    function mint(address to, uint256 amount) external;
    function burn(uint256 amount) external;
    function burnFrom(address account, uint256 amount) external;
    
    // 管理功能
    function blacklistAddress(address account) external;
    function whitelistAddress(address account) external;
    function isBlacklisted(address account) external view returns (bool);
    
    // 暂停功能
    function pause() external;
    function unpause() external;
    function paused() external view returns (bool);
    
    // 供应量信息
    function maxSupply() external view returns (uint256);
    function remainingSupply() external view returns (uint256);
    
    // 事件
    event TokensMinted(address indexed to, uint256 amount);
    event TokensBurned(address indexed from, uint256 amount);
    event AddressBlacklisted(address indexed account);
    event AddressWhitelisted(address indexed account);
}
```

### 1.2 IExpertRegistry (专家注册接口)

```solidity
interface IExpertRegistry {
    // 枚举定义
    enum ExpertStatus { Pending, Active, Suspended, Slashed, Retired }
    enum CertificationType { Staking, Invitation, ZKProof }
    
    // 结构体定义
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
    
    // 注册功能
    function registerExpertByStaking(
        address token,
        uint256 amount,
        string[] calldata domains
    ) external;
    
    function registerExpertByZKProof(
        bytes32 zkCommitment,
        bytes calldata zkProof,
        string[] calldata domains
    ) external;
    
    function registerExpertByInvitation(
        address expertAddress,
        bytes32 invitationCode,
        string[] calldata domains
    ) external;
    
    // 管理功能
    function updateExpertStatus(address expertAddress, ExpertStatus newStatus) external;
    function updateExpertDomains(address expertAddress, string[] calldata newDomains) external;
    function updateReputationScore(address expertAddress, uint256 newScore) external;
    
    // 查询功能
    function isValidExpert(address expertAddress) external view returns (bool);
    function getExpertInfo(address expertAddress) external view returns (ExpertInfo memory);
    function getExpertsByDomain(string calldata domain) external view returns (address[] memory);
    function getTotalExperts() external view returns (uint256);
    function getActiveExperts() external view returns (address[] memory);
    
    // 质押相关
    function getStakingRequirement(address token) external view returns (uint256 minAmount, uint256 lockPeriod);
    function updateStakingRequirement(address token, uint256 minAmount, uint256 lockPeriod) external;
    
    // 事件
    event ExpertRegistered(address indexed expert, CertificationType certType, string[] domains);
    event ExpertStatusChanged(address indexed expert, ExpertStatus oldStatus, ExpertStatus newStatus);
    event ExpertDomainsUpdated(address indexed expert, string[] newDomains);
    event StakingRequirementUpdated(address indexed token, uint256 minAmount, uint256 lockPeriod);
    event ZKProofVerified(address indexed expert, bytes32 commitment);
    event ReputationScoreUpdated(address indexed expert, uint256 oldScore, uint256 newScore);
}
```

### 1.3 IDatasetMarket (数据集市场接口)

```solidity
interface IDatasetMarket {
    // 结构体定义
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
    
    // 数据集管理
    function listDataset(
        string calldata metadataURI,
        string calldata dataURI,
        uint256 price,
        string[] calldata tags,
        string calldata category
    ) external returns (uint256 datasetId);
    
    function updateDatasetPrice(uint256 datasetId, uint256 newPrice) external;
    function updateDatasetMetadata(uint256 datasetId, string calldata newMetadataURI) external;
    function deactivateDataset(uint256 datasetId) external;
    function reactivateDataset(uint256 datasetId) external;
    
    // 购买功能
    function purchaseDataset(uint256 datasetId) external;
    function batchPurchaseDatasets(uint256[] calldata datasetIds) external;
    
    // 评分功能
    function rateDataset(uint256 datasetId, uint256 rating, string calldata review) external;
    function updateRating(uint256 datasetId, uint256 newRating, string calldata newReview) external;
    
    // 查询功能
    function getDatasetInfo(uint256 datasetId) external view returns (DatasetInfo memory);
    function getPurchaseInfo(uint256 purchaseId) external view returns (PurchaseInfo memory);
    function hasAccess(address user, uint256 datasetId) external view returns (bool);
    function getUserDatasets(address user) external view returns (uint256[] memory);
    function getUserPurchases(address user) external view returns (uint256[] memory);
    function getDatasetsByCategory(string calldata category) external view returns (uint256[] memory);
    function searchDatasets(string calldata keyword) external view returns (uint256[] memory);
    
    // 统计功能
    function getTotalDatasets() external view returns (uint256);
    function getTotalSales() external view returns (uint256);
    function getTotalVolume() external view returns (uint256);
    function getTopRatedDatasets(uint256 limit) external view returns (uint256[] memory);
    function getBestSellingDatasets(uint256 limit) external view returns (uint256[] memory);
    
    // 手续费管理
    function getPlatformFeeRate() external view returns (uint256);
    function updatePlatformFeeRate(uint256 newFeeRate) external;
    
    // 事件
    event DatasetListed(uint256 indexed datasetId, address indexed owner, uint256 price, string category);
    event DatasetUpdated(uint256 indexed datasetId, uint256 newPrice, string newMetadataURI);
    event DatasetStatusChanged(uint256 indexed datasetId, bool isActive);
    event DatasetPurchased(uint256 indexed datasetId, address indexed buyer, uint256 price, uint256 accessTokenId);
    event DatasetRated(uint256 indexed datasetId, address indexed rater, uint256 rating, string review);
    event RatingUpdated(uint256 indexed datasetId, address indexed rater, uint256 oldRating, uint256 newRating);
    event PlatformFeeUpdated(uint256 oldFeeRate, uint256 newFeeRate);
}
```

### 1.4 IChallengeSystem (挑战系统接口)

```solidity
interface IChallengeSystem {
    // 枚举定义
    enum ChallengeStatus { Pending, InProgress, Resolved, Rejected, Expired }
    enum ChallengeResult { None, Upheld, Dismissed }
    enum ChallengeType { DatasetQuality, ExpertMisconduct, FraudulentRating }
    
    // 结构体定义
    struct ChallengeInfo {
        uint256 challengeId;
        address challenger;
        address challengedExpert;
        uint256 targetDatasetId;
        ChallengeType challengeType;
        string reason;
        bytes evidence;
        uint256 stake;
        ChallengeStatus status;
        ChallengeResult result;
        uint256 createdAt;
        uint256 resolvedAt;
        uint256 expiresAt;
        address[] arbitrators;
        uint256 upvotes;
        uint256 downvotes;
    }
    
    // 挑战管理
    function createChallenge(
        address challengedExpert,
        uint256 targetDatasetId,
        ChallengeType challengeType,
        string calldata reason,
        bytes calldata evidence
    ) external returns (uint256 challengeId);
    
    function respondToChallenge(
        uint256 challengeId,
        string calldata response,
        bytes calldata counterEvidence
    ) external;
    
    function withdrawChallenge(uint256 challengeId) external;
    
    // 仲裁功能
    function vote(uint256 challengeId, bool support, string calldata reasoning) external;
    function changeVote(uint256 challengeId, bool newSupport, string calldata newReasoning) external;
    function finalizeChallenge(uint256 challengeId) external;
    
    // 申诉功能
    function appealChallenge(uint256 challengeId, string calldata appealReason) external;
    function resolveAppeal(uint256 challengeId, bool upholdOriginal) external;
    
    // 查询功能
    function getChallengeInfo(uint256 challengeId) external view returns (ChallengeInfo memory);
    function getUserChallenges(address user) external view returns (uint256[] memory);
    function getExpertChallenges(address expert) external view returns (uint256[] memory);
    function getActiveChallenges() external view returns (uint256[] memory);
    function getPendingChallenges() external view returns (uint256[] memory);
    
    // 统计功能
    function getTotalChallenges() external view returns (uint256);
    function getSuccessfulChallenges() external view returns (uint256);
    function getChallengeSuccessRate() external view returns (uint256);
    
    // 配置管理
    function getChallengeStakeAmount() external view returns (uint256);
    function getArbitrationPeriod() external view returns (uint256);
    function getSlashPercentage() external view returns (uint256);
    function updateChallengeParameters(
        uint256 newStakeAmount,
        uint256 newArbitrationPeriod,
        uint256 newSlashPercentage
    ) external;
    
    // 事件
    event ChallengeCreated(
        uint256 indexed challengeId,
        address indexed challenger,
        address indexed challengedExpert,
        ChallengeType challengeType
    );
    event ChallengeResponded(uint256 indexed challengeId, address indexed expert, string response);
    event ChallengeVoted(uint256 indexed challengeId, address indexed arbitrator, bool support);
    event ChallengeResolved(uint256 indexed challengeId, ChallengeResult result, uint256 timestamp);
    event ChallengeAppealed(uint256 indexed challengeId, address indexed appellant, string reason);
    event ExpertSlashed(address indexed expert, uint256 amount, uint256 challengeId);
    event ChallengeParametersUpdated(uint256 stakeAmount, uint256 arbitrationPeriod, uint256 slashPercentage);
}
```

### 1.5 IReputationSystem (声誉系统接口)

```solidity
interface IReputationSystem {
    // 枚举定义
    enum ReputationTier { Bronze, Silver, Gold, Platinum, Diamond }
    enum ReputationAction { Evaluation, Challenge, Penalty, Bonus }
    
    // 结构体定义
    struct ReputationRecord {
        uint256 score;
        ReputationTier tier;
        uint256 totalEvaluations;
        uint256 successfulEvaluations;
        uint256 totalChallenges;
        uint256 successfulChallenges;
        uint256 lastUpdateTime;
        uint256[] nftTokenIds;
    }
    
    struct ReputationHistory {
        uint256 timestamp;
        ReputationAction action;
        int256 scoreChange;
        string description;
        uint256 relatedId; // 相关的数据集ID或挑战ID
    }
    
    // 声誉管理
    function updateReputation(
        address expert,
        int256 scoreChange,
        ReputationAction action,
        string calldata description,
        uint256 relatedId
    ) external;
    
    function batchUpdateReputation(
        address[] calldata experts,
        int256[] calldata scoreChanges,
        ReputationAction action,
        string calldata description
    ) external;
    
    // 等级管理
    function calculateTier(uint256 score) external pure returns (ReputationTier);
    function getTierThreshold(ReputationTier tier) external view returns (uint256);
    function updateTierThresholds(uint256[] calldata newThresholds) external;
    
    // NFT奖励
    function mintTierNFT(address expert, ReputationTier tier) external returns (uint256 tokenId);
    function mintAchievementNFT(address expert, string calldata achievement) external returns (uint256 tokenId);
    
    // 查询功能
    function getReputationRecord(address expert) external view returns (ReputationRecord memory);
    function getReputationHistory(address expert) external view returns (ReputationHistory[] memory);
    function getExpertsByTier(ReputationTier tier) external view returns (address[] memory);
    function getTopExperts(uint256 limit) external view returns (address[] memory);
    
    // 统计功能
    function getTotalExperts() external view returns (uint256);
    function getAverageReputation() external view returns (uint256);
    function getTierDistribution() external view returns (uint256[] memory);
    
    // 奖励配置
    function getTierReward(ReputationTier tier) external view returns (uint256);
    function updateTierRewards(uint256[] calldata newRewards) external;
    
    // 惩罚功能
    function penalizeExpert(address expert, uint256 penalty, string calldata reason) external;
    function rehabilitateExpert(address expert, uint256 bonus, string calldata reason) external;
    
    // 事件
    event ReputationUpdated(
        address indexed expert,
        uint256 oldScore,
        uint256 newScore,
        ReputationTier oldTier,
        ReputationTier newTier,
        ReputationAction action
    );
    event TierNFTMinted(address indexed expert, uint256 indexed tokenId, ReputationTier tier);
    event AchievementNFTMinted(address indexed expert, uint256 indexed tokenId, string achievement);
    event ExpertPenalized(address indexed expert, uint256 penalty, string reason);
    event ExpertRehabilitated(address indexed expert, uint256 bonus, string reason);
    event TierThresholdsUpdated(uint256[] newThresholds);
    event TierRewardsUpdated(uint256[] newRewards);
}
```

### 1.6 IStakingManager (质押管理接口)

```solidity
interface IStakingManager {
    // 结构体定义
    struct StakeInfo {
        address token;
        uint256 amount;
        uint256 lockUntil;
        uint256 rewardDebt;
        uint256 stakedAt;
        bool isSlashed;
    }
    
    struct StakingPool {
        address token;
        uint256 totalStaked;
        uint256 rewardRate;
        uint256 lastUpdateTime;
        uint256 accRewardPerShare;
        bool isActive;
    }
    
    // 质押功能
    function stake(address user, address token, uint256 amount) external;
    function unstake(address token, uint256 amount) external;
    function emergencyUnstake(address token) external;
    
    // 奖励功能
    function claimRewards(address token) external;
    function claimAllRewards() external;
    function calculateRewards(address user, address token) external view returns (uint256);
    function calculateTotalRewards(address user) external view returns (uint256);
    
    // 惩罚功能
    function slash(address user, uint256 amount) external;
    function slashPercentage(address user, uint256 percentage) external;
    function restoreSlashedAmount(address user, uint256 amount) external;
    
    // 查询功能
    function getStakeInfo(address user, address token) external view returns (StakeInfo memory);
    function getUserStakes(address user) external view returns (StakeInfo[] memory);
    function getTotalStaked(address user) external view returns (uint256);
    function getTotalStakedInToken(address token) external view returns (uint256);
    function getStakingPool(address token) external view returns (StakingPool memory);
    
    // 池管理
    function addStakingPool(address token, uint256 rewardRate) external;
    function updateRewardRate(address token, uint256 newRewardRate) external;
    function pausePool(address token) external;
    function unpausePool(address token) external;
    
    // 锁定期管理
    function getLockPeriod(address token) external view returns (uint256);
    function updateLockPeriod(address token, uint256 newLockPeriod) external;
    function canUnstake(address user, address token) external view returns (bool);
    
    // 事件
    event Staked(address indexed user, address indexed token, uint256 amount, uint256 lockUntil);
    event Unstaked(address indexed user, address indexed token, uint256 amount);
    event RewardsClaimed(address indexed user, address indexed token, uint256 amount);
    event Slashed(address indexed user, address indexed token, uint256 amount, string reason);
    event SlashRestored(address indexed user, address indexed token, uint256 amount);
    event StakingPoolAdded(address indexed token, uint256 rewardRate);
    event RewardRateUpdated(address indexed token, uint256 oldRate, uint256 newRate);
    event PoolStatusChanged(address indexed token, bool isActive);
    event LockPeriodUpdated(address indexed token, uint256 oldPeriod, uint256 newPeriod);
}
```

### 1.7 INFTManager (NFT管理接口)

```solidity
interface INFTManager {
    // 枚举定义
    enum NFTType { AccessToken, ReputationBadge, Achievement, Membership }
    
    // 结构体定义
    struct NFTMetadata {
        NFTType nftType;
        uint256 associatedId;
        uint256 mintTime;
        string metadataURI;
        bool isTransferable;
        uint256 expiresAt;
    }
    
    // 铸造功能
    function mintAccessToken(
        address to,
        uint256 datasetId,
        string calldata metadataURI
    ) external returns (uint256 tokenId);
    
    function mintReputationNFT(
        address to,
        ReputationTier tier,
        string calldata metadataURI
    ) external returns (uint256 tokenId);
    
    function mintAchievementNFT(
        address to,
        string calldata achievement,
        string calldata metadataURI
    ) external returns (uint256 tokenId);
    
    function batchMint(
        address[] calldata recipients,
        NFTType[] calldata nftTypes,
        uint256[] calldata associatedIds,
        string[] calldata metadataURIs
    ) external returns (uint256[] memory tokenIds);
    
    // 销毁功能
    function burn(uint256 tokenId) external;
    function burnBatch(uint256[] calldata tokenIds) external;
    function burnExpired() external;
    
    // 元数据管理
    function updateMetadata(uint256 tokenId, string calldata newMetadataURI) external;
    function setBaseURI(string calldata newBaseURI) external;
    function setTokenURI(uint256 tokenId, string calldata tokenURI) external;
    
    // 转移控制
    function setTransferable(uint256 tokenId, bool transferable) external;
    function setExpirationTime(uint256 tokenId, uint256 expiresAt) external;
    function isTransferable(uint256 tokenId) external view returns (bool);
    function isExpired(uint256 tokenId) external view returns (bool);
    
    // 查询功能
    function getNFTMetadata(uint256 tokenId) external view returns (NFTMetadata memory);
    function getTokensByOwner(address owner) external view returns (uint256[] memory);
    function getTokensByType(NFTType nftType) external view returns (uint256[] memory);
    function getAccessTokens(address owner) external view returns (uint256[] memory);
    function getReputationBadges(address owner) external view returns (uint256[] memory);
    function getAchievements(address owner) external view returns (uint256[] memory);
    
    // 验证功能
    function verifyAccess(address user, uint256 datasetId) external view returns (bool);
    function verifyReputationTier(address user, ReputationTier minTier) external view returns (bool);
    function verifyAchievement(address user, string calldata achievement) external view returns (bool);
    
    // 统计功能
    function getTotalSupply() external view returns (uint256);
    function getTotalSupplyByType(NFTType nftType) external view returns (uint256);
    function getActiveTokens() external view returns (uint256);
    function getExpiredTokens() external view returns (uint256);
    
    // 事件
    event NFTMinted(
        address indexed to,
        uint256 indexed tokenId,
        NFTType nftType,
        uint256 associatedId,
        string metadataURI
    );
    event NFTBurned(uint256 indexed tokenId, address indexed owner);
    event MetadataUpdated(uint256 indexed tokenId, string newMetadataURI);
    event TransferabilityChanged(uint256 indexed tokenId, bool isTransferable);
    event ExpirationSet(uint256 indexed tokenId, uint256 expiresAt);
    event BaseURIUpdated(string newBaseURI);
}
```

## 2. 事件规范

### 2.1 事件命名规范

- **动作类事件**: 使用过去式，如 `Created`, `Updated`, `Deleted`
- **状态类事件**: 使用形容词，如 `Activated`, `Paused`, `Approved`
- **转移类事件**: 使用 `Transfer`, `Moved`, `Migrated`

### 2.2 事件参数规范

```solidity
// 标准事件格式
event ActionPerformed(
    address indexed actor,        // 执行者 (indexed)
    uint256 indexed targetId,     // 目标ID (indexed)
    uint256 indexed timestamp,    // 时间戳 (indexed)
    bytes32 actionType,          // 动作类型
    bytes data                   // 额外数据
);

// 具体示例
event DatasetPurchased(
    address indexed buyer,        // 购买者
    uint256 indexed datasetId,    // 数据集ID
    uint256 indexed timestamp,    // 购买时间
    uint256 price,               // 价格
    uint256 accessTokenId        // 访问令牌ID
);
```

### 2.3 事件索引策略

- **最多3个indexed参数**: Solidity限制
- **主要查询字段**: 设为indexed
- **时间戳**: 通常设为indexed便于时间范围查询
- **金额**: 通常不设为indexed（除非需要按金额范围查询）

## 3. 错误处理规范

### 3.1 自定义错误定义

```solidity
// 使用自定义错误（Gas效率更高）
error InsufficientBalance(uint256 available, uint256 required);
error UnauthorizedAccess(address caller, bytes32 requiredRole);
error InvalidParameter(string paramName, string reason);
error ContractPaused(string contractName);
error DeadlineExceeded(uint256 deadline, uint256 currentTime);

// 专家注册相关错误
error ExpertAlreadyRegistered(address expert);
error ExpertNotFound(address expert);
error InvalidStakeAmount(uint256 provided, uint256 required);
error InvalidZKProof(bytes32 commitment);
error ExpertSuspended(address expert);

// 数据集市场相关错误
error DatasetNotFound(uint256 datasetId);
error DatasetNotActive(uint256 datasetId);
error UnauthorizedDatasetAccess(address user, uint256 datasetId);
error InvalidPrice(uint256 price);
error AlreadyPurchased(address buyer, uint256 datasetId);

// 挑战系统相关错误
error ChallengeNotFound(uint256 challengeId);
error ChallengeExpired(uint256 challengeId);
error AlreadyVoted(address arbitrator, uint256 challengeId);
error InsufficientChallengeStake(uint256 provided, uint256 required);
error InvalidChallengeStatus(uint256 challengeId, ChallengeStatus current);
```

### 3.2 错误处理模式

```solidity
// 输入验证模式
function validateInput(uint256 amount, address recipient) internal pure {
    if (amount == 0) revert InvalidParameter("amount", "Cannot be zero");
    if (recipient == address(0)) revert InvalidParameter("recipient", "Cannot be zero address");
}

// 状态检查模式
function checkContractState() internal view {
    if (paused()) revert ContractPaused("ExpertRegistry");
}

// 权限检查模式
function checkPermission(bytes32 role) internal view {
    if (!hasRole(role, msg.sender)) {
        revert UnauthorizedAccess(msg.sender, role);
    }
}
```

## 4. 集成规范

### 4.1 合约间调用规范

```solidity
// 接口注入模式
contract ExpertRegistry {
    IStakingManager public stakingManager;
    IReputationSystem public reputationSystem;
    IZKVerifier public zkVerifier;
    
    constructor(
        address _stakingManager,
        address _reputationSystem,
        address _zkVerifier
    ) {
        stakingManager = IStakingManager(_stakingManager);
        reputationSystem = IReputationSystem(_reputationSystem);
        zkVerifier = IZKVerifier(_zkVerifier);
    }
    
    // 更新依赖合约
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
}
```

### 4.2 回调机制规范

```solidity
// 回调接口定义
interface IExpertRegistryCallback {
    function onExpertRegistered(address expert, CertificationType certType) external;
    function onExpertStatusChanged(address expert, ExpertStatus newStatus) external;
}

// 回调实现
contract ExpertRegistry {
    mapping(address => bool) public callbacks;
    
    function registerCallback(address callback) external onlyRole(ADMIN_ROLE) {
        callbacks[callback] = true;
    }
    
    function _notifyCallbacks(address expert, CertificationType certType) internal {
        // 遍历所有注册的回调
        // 注意：实际实现中应该使用数组存储回调地址
    }
}
```

### 4.3 数据同步规范

```solidity
// 数据同步事件
event DataSyncRequired(
    address indexed sourceContract,
    address indexed targetContract,
    bytes32 indexed dataType,
    bytes data
);

// 同步接口
interface IDataSyncReceiver {
    function syncData(bytes32 dataType, bytes calldata data) external;
}

// 同步实现
function syncReputationData(address expert, uint256 newScore) external {
    require(msg.sender == address(reputationSystem), "Unauthorized");
    
    // 更新本地数据
    experts[expert].reputationScore = newScore;
    
    // 触发同步事件
    emit DataSyncRequired(
        address(this),
        address(datasetMarket),
        keccak256("REPUTATION_UPDATE"),
        abi.encode(expert, newScore)
    );
}
```

## 5. 安全规范

### 5.1 访问控制规范

```solidity
// 角色定义
bytes32 public constant ADMIN_ROLE = keccak256("ADMIN_ROLE");
bytes32 public constant OPERATOR_ROLE = keccak256("OPERATOR_ROLE");
bytes32 public constant VERIFIER_ROLE = keccak256("VERIFIER_ROLE");
bytes32 public constant EMERGENCY_ROLE = keccak256("EMERGENCY_ROLE");

// 权限检查修饰符
modifier onlyAdmin() {
    require(hasRole(ADMIN_ROLE, msg.sender), "Admin role required");
    _;
}

modifier onlyOperator() {
    require(hasRole(OPERATOR_ROLE, msg.sender), "Operator role required");
    _;
}

modifier onlyValidExpert() {
    require(expertRegistry.isValidExpert(msg.sender), "Valid expert required");
    _;
}
```

### 5.2 重入攻击防护

```solidity
// 使用OpenZeppelin的ReentrancyGuard
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

contract DatasetMarket is ReentrancyGuard {
    function purchaseDataset(uint256 datasetId) external nonReentrant {
        // 实现购买逻辑
    }
}

// 检查-效果-交互模式
function withdraw(uint256 amount) external {
    // 检查
    require(balances[msg.sender] >= amount, "Insufficient balance");
    
    // 效果
    balances[msg.sender] -= amount;
    
    // 交互
    (bool success, ) = msg.sender.call{value: amount}("");
    require(success, "Transfer failed");
}
```

### 5.3 整数溢出防护

```solidity
// 使用SafeMath或Solidity 0.8+的内置检查
import "@openzeppelin/contracts/utils/math/SafeMath.sol";

// Solidity 0.8+自动检查溢出
function calculateReward(uint256 base, uint256 multiplier) internal pure returns (uint256) {
    return base * multiplier; // 自动检查溢出
}

// 手动检查关键计算
function safeMultiply(uint256 a, uint256 b) internal pure returns (uint256) {
    if (a == 0) return 0;
    uint256 c = a * b;
    require(c / a == b, "Multiplication overflow");
    return c;
}
```

## 6. Gas优化规范

### 6.1 存储优化

```solidity
// 打包结构体
struct PackedExpert {
    address expertAddress;      // 20 bytes
    uint96 stakedAmount;       // 12 bytes (足够大多数情况)
    // 总共32 bytes，占用1个存储槽
}

// 使用mapping代替数组查找
mapping(address => bool) public isExpert;
// 而不是
address[] public experts;

// 批量操作
function batchUpdateReputation(
    address[] calldata experts,
    uint256[] calldata scores
) external {
    require(experts.length == scores.length, "Length mismatch");
    for (uint256 i = 0; i < experts.length; i++) {
        _updateReputation(experts[i], scores[i]);
    }
}
```

### 6.2 计算优化

```solidity
// 使用位运算
function isEven(uint256 number) internal pure returns (bool) {
    return number & 1 == 0;
}

// 预计算常量
uint256 private constant PERCENTAGE_BASE = 10000;
uint256 private constant PLATFORM_FEE = 300; // 3%

function calculateFee(uint256 amount) internal pure returns (uint256) {
    return (amount * PLATFORM_FEE) / PERCENTAGE_BASE;
}

// 短路评估
function isValidExpertAndActive(address expert) external view returns (bool) {
    return experts[expert].expertAddress != address(0) && 
           experts[expert].status == ExpertStatus.Active;
}
```

## 7. 升级规范

### 7.1 代理模式实现

```solidity
// 使用OpenZeppelin的升级代理
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";
import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";

contract ExpertRegistryV1 is Initializable, AccessControlUpgradeable {
    function initialize() public initializer {
        __AccessControl_init();
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
    }
    
    // 版本信息
    function version() external pure returns (string memory) {
        return "1.0.0";
    }
}

// 升级版本
contract ExpertRegistryV2 is ExpertRegistryV1 {
    // 新增存储变量（只能追加）
    mapping(address => uint256) public expertLevels;
    
    // 新增功能
    function setExpertLevel(address expert, uint256 level) external onlyRole(ADMIN_ROLE) {
        expertLevels[expert] = level;
    }
    
    function version() external pure override returns (string memory) {
        return "2.0.0";
    }
}
```

### 7.2 数据迁移规范

```solidity
// 迁移接口
interface IMigration {
    function migrate() external;
    function isMigrationComplete() external view returns (bool);
}

// 迁移实现
contract ExpertRegistryMigration is IMigration {
    ExpertRegistryV1 public oldContract;
    ExpertRegistryV2 public newContract;
    
    bool public migrationComplete;
    
    function migrate() external override {
        require(!migrationComplete, "Migration already complete");
        
        // 执行数据迁移逻辑
        // ...
        
        migrationComplete = true;
    }
}
```

这个技术规范文档为Dexpert项目的智能合约开发提供了详细的接口定义、事件规范、错误处理、集成方式、安全措施和优化策略，确保合约的标准化、安全性和可维护性。