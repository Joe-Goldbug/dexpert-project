# Dexpert 智能合约开发计划

## 1. 开发阶段规划

### 1.1 第一阶段：基础设施合约 (2-3周)

#### 1.1.1 DexpertToken (ERC-20代币)
**开发时间**: 3-4天
**优先级**: 高
**依赖**: 无

**功能清单**:
- [x] 基础ERC-20功能
- [x] 铸造和销毁机制
- [x] 权限控制 (AccessControl)
- [x] 暂停机制 (Pausable)
- [x] 黑名单功能
- [x] 最大供应量限制

**技术要点**:
```solidity
// 关键接口
interface IDexpertToken {
    function mint(address to, uint256 amount) external;
    function burn(uint256 amount) external;
    function blacklistAddress(address account) external;
    function pause() external;
    function unpause() external;
}
```

**测试用例**:
- 代币铸造和销毁
- 权限控制测试
- 黑名单功能测试
- 暂停机制测试
- 最大供应量限制测试

#### 1.1.2 NFTManager (NFT管理合约)
**开发时间**: 4-5天
**优先级**: 高
**依赖**: 无

**功能清单**:
- [x] ERC-721基础功能
- [x] 多类型NFT支持
- [x] 元数据管理
- [x] 批量铸造
- [x] 权限控制

**技术要点**:
```solidity
enum NFTType {
    AccessToken,     // 数据集访问令牌
    ReputationBadge, // 声誉徽章
    Achievement      // 成就NFT
}

struct NFTMetadata {
    NFTType nftType;
    uint256 associatedId;
    uint256 mintTime;
    string metadataURI;
}
```

#### 1.1.3 Treasury (资金管理合约)
**开发时间**: 2-3天
**优先级**: 中
**依赖**: DexpertToken

**功能清单**:
- [x] 多签钱包集成
- [x] 资金分配管理
- [x] 手续费收集
- [x] 奖励分发
- [x] 紧急提取机制

### 1.2 第二阶段：核心业务合约 (4-5周)

#### 1.2.1 ExpertRegistry (专家注册系统)
**开发时间**: 7-10天
**优先级**: 高
**依赖**: DexpertToken, StakingManager, ZKVerifier

**功能清单**:
- [x] 质押方式注册
- [x] ZK证明注册
- [x] 邀请方式注册
- [x] 专家状态管理
- [x] 专业领域管理
- [x] 专家信息查询

**技术实现细节**:
```solidity
// 专家注册接口
interface IExpertRegistry {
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
    
    function isValidExpert(address expertAddress) external view returns (bool);
}
```

**开发步骤**:
1. 实现基础数据结构
2. 实现质押注册逻辑
3. 集成ZK验证器
4. 实现邀请注册
5. 添加状态管理功能
6. 编写完整测试用例

#### 1.2.2 StakingManager (质押管理)
**开发时间**: 5-7天
**优先级**: 高
**依赖**: DexpertToken, Treasury

**功能清单**:
- [x] 多代币质押支持
- [x] 质押锁定期管理
- [x] Slash惩罚机制
- [x] 质押奖励计算
- [x] 紧急解锁机制

**技术实现**:
```solidity
struct StakeInfo {
    address token;
    uint256 amount;
    uint256 lockUntil;
    uint256 rewardDebt;
    bool isSlashed;
}

interface IStakingManager {
    function stake(address user, address token, uint256 amount) external;
    function unstake(address token, uint256 amount) external;
    function slash(address user, uint256 amount) external;
    function calculateRewards(address user) external view returns (uint256);
}
```

#### 1.2.3 ZKVerifier (ZK验证器)
**开发时间**: 10-14天
**优先级**: 高
**依赖**: Circom电路

**功能清单**:
- [x] 专家身份证明验证
- [x] TLS证明验证
- [x] 证书哈希验证
- [x] 机构签名验证
- [x] 批量验证优化

**ZK电路设计**:
```circom
// 专家身份证明电路
template ExpertIdentityProof() {
    signal private input certificate_hash;
    signal private input expert_secret;
    signal private input institution_sig;
    
    signal input institution_pubkey;
    signal input domain_hash;
    
    signal output proof_hash;
    signal output expert_commitment;
    
    // 验证逻辑实现
    component hasher = Poseidon(3);
    component sig_verifier = EdDSAVerifier();
    // ...
}
```

**开发步骤**:
1. 设计ZK电路
2. 编译生成验证密钥
3. 实现Solidity验证器
4. 集成到专家注册系统
5. 性能优化和测试

#### 1.2.4 ReputationSystem (声誉系统)
**开发时间**: 6-8天
**优先级**: 中
**依赖**: ExpertRegistry, NFTManager, RewardDistributor

**功能清单**:
- [x] 声誉分数计算
- [x] 等级系统管理
- [x] NFT奖励发放
- [x] 声誉历史记录
- [x] 惩罚机制

### 1.3 第三阶段：市场交易合约 (3-4周)

#### 1.3.1 DatasetMarket (数据集市场)
**开发时间**: 8-10天
**优先级**: 高
**依赖**: DexpertToken, NFTManager, ExpertRegistry

**功能清单**:
- [x] 数据集上架管理
- [x] 购买交易处理
- [x] 权限NFT发放
- [x] 手续费计算
- [x] 评分系统集成

**核心交易逻辑**:
```solidity
function purchaseDataset(uint256 datasetId) external {
    Dataset storage dataset = datasets[datasetId];
    require(dataset.isActive, "Dataset not active");
    
    uint256 price = dataset.price;
    uint256 platformFee = (price * platformFeeRate) / FEE_DENOMINATOR;
    uint256 ownerAmount = price - platformFee;
    
    // 代币转移
    dexpertToken.safeTransferFrom(msg.sender, dataset.owner, ownerAmount);
    dexpertToken.safeTransferFrom(msg.sender, address(treasury), platformFee);
    
    // 铸造访问NFT
    uint256 accessTokenId = nftManager.mintAccessToken(msg.sender, datasetId);
    
    // 记录购买信息
    // ...
}
```

#### 1.3.2 ChallengeSystem (挑战系统)
**开发时间**: 10-12天
**优先级**: 中
**依赖**: ExpertRegistry, StakingManager, ReputationSystem

**功能清单**:
- [x] 挑战发起机制
- [x] 仲裁投票系统
- [x] Slash执行逻辑
- [x] 争议解决流程
- [x] 时间锁机制

**挑战流程设计**:
```solidity
// 挑战状态机
enum ChallengeStatus {
    Pending,     // 待处理
    InProgress,  // 仲裁中
    Resolved,    // 已解决
    Rejected     // 已拒绝
}

// 挑战解决逻辑
function _tryResolveChallenge(uint256 challengeId) internal {
    Challenge storage challenge = challenges[challengeId];
    uint256 totalVotes = challenge.upvotes + challenge.downvotes;
    
    if (totalVotes >= minArbitrators) {
        if (challenge.upvotes > challenge.downvotes) {
            // 挑战成功，执行slash
            _executeSlash(challenge.challengedExpert);
        }
        challenge.status = ChallengeStatus.Resolved;
    }
}
```

### 1.4 第四阶段：治理和高级功能 (2-3周)

#### 1.4.1 DexpertDAO (去中心化治理)
**开发时间**: 7-10天
**优先级**: 低
**依赖**: DexpertToken, 所有核心合约

**功能清单**:
- [x] 提案创建和投票
- [x] 参数调整治理
- [x] 合约升级治理
- [x] 资金使用治理
- [x] 紧急暂停治理

#### 1.4.2 RewardDistributor (奖励分发)
**开发时间**: 4-5天
**优先级**: 中
**依赖**: DexpertToken, Treasury, ReputationSystem

**功能清单**:
- [x] 自动奖励分发
- [x] 多种奖励类型
- [x] 奖励池管理
- [x] 分发历史记录

## 2. 技术实现细节

### 2.1 开发环境配置

#### 2.1.1 工具链选择
```json
{
  "framework": "Hardhat",
  "language": "Solidity ^0.8.19",
  "testing": "Mocha + Chai + Waffle",
  "coverage": "solidity-coverage",
  "linting": "solhint + prettier",
  "deployment": "hardhat-deploy",
  "verification": "hardhat-etherscan"
}
```

#### 2.1.2 项目结构
```
contracts/
├── core/
│   ├── DexpertToken.sol
│   ├── ExpertRegistry.sol
│   ├── DatasetMarket.sol
│   └── ReputationSystem.sol
├── infrastructure/
│   ├── NFTManager.sol
│   ├── StakingManager.sol
│   ├── Treasury.sol
│   └── ZKVerifier.sol
├── governance/
│   ├── DexpertDAO.sol
│   └── ProposalManager.sol
├── interfaces/
│   └── I*.sol
├── libraries/
│   └── *.sol
└── mocks/
    └── Mock*.sol
```

### 2.2 安全最佳实践

#### 2.2.1 通用安全措施
```solidity
// 1. 重入攻击防护
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";

// 2. 整数溢出防护
import "@openzeppelin/contracts/utils/math/SafeMath.sol";

// 3. 权限控制
import "@openzeppelin/contracts/access/AccessControl.sol";

// 4. 暂停机制
import "@openzeppelin/contracts/security/Pausable.sol";

// 5. 安全的代币转移
import "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";
```

#### 2.2.2 特定安全考虑
- **质押合约**: 防止质押代币被恶意提取
- **挑战系统**: 防止仲裁者串通作弊
- **ZK验证**: 确保证明的完整性和正确性
- **NFT管理**: 防止重复铸造和非法转移

### 2.3 Gas优化策略

#### 2.3.1 存储优化
```solidity
// 使用packed结构体减少存储槽
struct PackedExpert {
    address expertAddress;      // 20 bytes
    uint96 stakedAmount;       // 12 bytes (足够大多数情况)
    // 总共32 bytes，占用1个存储槽
}

// 使用mapping代替数组进行查找
mapping(address => bool) public isExpert;
// 而不是
address[] public experts;
```

#### 2.3.2 计算优化
```solidity
// 使用位运算代替除法
function calculateFee(uint256 amount) internal pure returns (uint256) {
    // 3% = 3/100 ≈ 77/2560 (使用位移)
    return (amount * 77) >> 8; // 除以256，近似3%
}

// 批量操作减少交易次数
function batchMintNFT(address[] calldata recipients, uint256[] calldata datasetIds) external {
    require(recipients.length == datasetIds.length, "Length mismatch");
    for (uint256 i = 0; i < recipients.length; i++) {
        _mintAccessToken(recipients[i], datasetIds[i]);
    }
}
```

### 2.4 升级机制设计

#### 2.4.1 代理模式实现
```solidity
// 使用OpenZeppelin的透明代理
import "@openzeppelin/contracts/proxy/transparent/TransparentUpgradeableProxy.sol";
import "@openzeppelin/contracts/proxy/transparent/ProxyAdmin.sol";

// 实现合约需要继承Initializable
import "@openzeppelin/contracts-upgradeable/proxy/utils/Initializable.sol";

contract ExpertRegistryV1 is Initializable, AccessControlUpgradeable {
    function initialize() public initializer {
        __AccessControl_init();
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
    }
}
```

#### 2.4.2 升级治理流程
1. 提案创建：提出合约升级提案
2. 社区讨论：7天讨论期
3. 投票表决：3天投票期
4. 时间锁执行：24小时时间锁
5. 升级执行：自动执行升级

## 3. 测试策略

### 3.1 单元测试计划

#### 3.1.1 测试覆盖率目标
- **代码覆盖率**: >95%
- **分支覆盖率**: >90%
- **函数覆盖率**: 100%

#### 3.1.2 测试用例设计
```javascript
// 示例：ExpertRegistry测试用例
describe("ExpertRegistry", function () {
  describe("registerExpertByStaking", function () {
    it("should register expert with valid stake", async function () {
      // 测试正常注册流程
    });
    
    it("should revert with insufficient stake", async function () {
      // 测试质押不足的情况
    });
    
    it("should revert if already registered", async function () {
      // 测试重复注册的情况
    });
  });
  
  describe("ZK proof registration", function () {
    it("should register with valid ZK proof", async function () {
      // 测试ZK证明注册
    });
    
    it("should revert with invalid proof", async function () {
      // 测试无效证明
    });
  });
});
```

### 3.2 集成测试计划

#### 3.2.1 业务流程测试
```javascript
// 完整的数据集交易流程测试
describe("Dataset Trading Flow", function () {
  it("should complete full trading cycle", async function () {
    // 1. 专家注册
    await expertRegistry.registerExpertByStaking(token.address, stakeAmount, domains);
    
    // 2. 数据集上架
    await datasetMarket.listDataset(metadataURI, dataURI, price);
    
    // 3. 数据集购买
    await datasetMarket.purchaseDataset(datasetId);
    
    // 4. 专家评分
    await datasetMarket.rateDataset(datasetId, rating);
    
    // 5. 验证结果
    expect(await nftManager.ownerOf(accessTokenId)).to.equal(buyer.address);
  });
});
```

### 3.3 安全测试计划

#### 3.3.1 常见漏洞测试
- **重入攻击测试**
- **整数溢出测试**
- **权限绕过测试**
- **前端运行攻击测试**
- **闪电贷攻击测试**

#### 3.3.2 模糊测试
```javascript
// 使用Echidna进行模糊测试
contract ExpertRegistryEchidna {
    ExpertRegistry registry;
    
    function echidna_expert_always_valid() public view returns (bool) {
        // 不变量：注册的专家总是有效的
        return true;
    }
}
```

## 4. 部署计划

### 4.1 网络部署顺序

#### 4.1.1 测试网部署
1. **本地测试网** (Hardhat Network)
   - 开发阶段使用
   - 快速迭代测试

2. **Goerli测试网**
   - 集成测试
   - 前端集成测试

3. **Sepolia测试网**
   - 最终测试
   - 安全审计

#### 4.1.2 主网部署
1. **Polygon主网** (Layer2)
   - 降低Gas费用
   - 提高交易速度

2. **Ethereum主网**
   - 核心资产存储
   - 重要治理决策

### 4.2 部署脚本设计

```javascript
// deploy/001_deploy_infrastructure.js
module.exports = async ({getNamedAccounts, deployments}) => {
  const {deploy} = deployments;
  const {deployer} = await getNamedAccounts();
  
  // 1. 部署代币合约
  const dexpertToken = await deploy('DexpertToken', {
    from: deployer,
    args: [],
    log: true,
  });
  
  // 2. 部署NFT管理合约
  const nftManager = await deploy('NFTManager', {
    from: deployer,
    args: [],
    log: true,
  });
  
  // 3. 部署资金管理合约
  const treasury = await deploy('Treasury', {
    from: deployer,
    args: [dexpertToken.address],
    log: true,
  });
};
```

### 4.3 合约验证和监控

#### 4.3.1 合约验证
```javascript
// 自动验证合约源码
npx hardhat verify --network mainnet DEPLOYED_CONTRACT_ADDRESS "Constructor argument 1"
```

#### 4.3.2 监控设置
```javascript
// 事件监控
const monitorEvents = async () => {
  expertRegistry.on('ExpertRegistered', (expert, certType, event) => {
    console.log(`New expert registered: ${expert}, type: ${certType}`);
    // 发送通知到监控系统
  });
  
  datasetMarket.on('DatasetPurchased', (datasetId, buyer, price, event) => {
    console.log(`Dataset ${datasetId} purchased by ${buyer} for ${price}`);
    // 更新分析数据
  });
};
```

## 5. 风险管理

### 5.1 技术风险

#### 5.1.1 智能合约风险
- **代码漏洞**: 进行多轮安全审计
- **升级风险**: 实现渐进式升级机制
- **依赖风险**: 使用经过验证的OpenZeppelin库

#### 5.1.2 ZK技术风险
- **电路复杂性**: 分阶段实现，先简单后复杂
- **性能问题**: 进行充分的性能测试
- **可信设置**: 使用通用的可信设置

### 5.2 运营风险

#### 5.2.1 经济模型风险
- **代币通胀**: 设置合理的铸造上限
- **激励失衡**: 动态调整奖励参数
- **攻击成本**: 确保攻击成本高于收益

#### 5.2.2 治理风险
- **中心化风险**: 逐步去中心化治理权限
- **治理攻击**: 设置合理的提案门槛
- **紧急响应**: 保留紧急暂停机制

### 5.3 应急预案

#### 5.3.1 紧急暂停机制
```solidity
// 紧急暂停功能
function emergencyPause() external onlyRole(EMERGENCY_ROLE) {
    _pause();
    emit EmergencyPaused(msg.sender, block.timestamp);
}

// 分级暂停机制
function pauseSpecificFunction(bytes4 functionSelector) external onlyRole(ADMIN_ROLE) {
    pausedFunctions[functionSelector] = true;
}
```

#### 5.3.2 资金保护机制
```solidity
// 资金提取限制
modifier withdrawalLimit(uint256 amount) {
    require(amount <= dailyWithdrawalLimit, "Exceeds daily limit");
    require(block.timestamp >= lastWithdrawal + 1 days, "Too frequent");
    _;
}
```

## 6. 时间线和里程碑

### 6.1 开发时间线

```
第1-3周：基础设施合约开发
├── 第1周：DexpertToken + NFTManager
├── 第2周：Treasury + 基础测试
└── 第3周：集成测试 + 优化

第4-8周：核心业务合约开发
├── 第4-5周：ExpertRegistry + StakingManager
├── 第6-7周：ZKVerifier + ReputationSystem
└── 第8周：集成测试 + 安全审计

第9-12周：市场交易合约开发
├── 第9-10周：DatasetMarket
├── 第11-12周：ChallengeSystem
└── 第12周：完整流程测试

第13-15周：治理和部署
├── 第13-14周：DexpertDAO + RewardDistributor
└── 第15周：主网部署准备
```

### 6.2 关键里程碑

- **里程碑1** (第3周末): 基础设施合约完成
- **里程碑2** (第8周末): 核心业务合约完成
- **里程碑3** (第12周末): 市场交易功能完成
- **里程碑4** (第15周末): 完整系统部署就绪

### 6.3 质量检查点

- **代码审查**: 每个合约完成后进行同行审查
- **安全审计**: 第8周和第12周进行专业安全审计
- **性能测试**: 第10周和第14周进行性能压力测试
- **用户测试**: 第13周进行用户体验测试

这个开发计划为Dexpert项目的智能合约开发提供了详细的路线图，确保项目能够按时、高质量地完成开发和部署。