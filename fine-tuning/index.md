下面按「原理根基 → 微调范式 → 工程实现 → 评估对齐 → 部署与业务闭环」这条线，给你当前市场上做**大模型微调（面向 SFT、对齐、Agent/RAG 配套微调、垂直领域模型）** 要求的具体内容，偏向面试、项目落地、岗位真实需求，不是纯论文堆砌。

## 一、基础前置原理（必问）
这一层是区分“会跑脚本”和“懂微调”的分界线：
1. **Transformer 基础**
   - QKV、多头注意力、RoPE / ALiBi / 位置编码、Causal Mask、Padding Mask；Pre-LN / Post-LN 差异；激活函数（GELU、SwiGLU）；MoE 结构原理（如果碰 Mixtral、Qwen MoE 这类）。
   - 张量维度变化、注意力分数计算、KV Cache 的原理（微调推理加速都依赖它）。
2. **预训练目标理解**
   - 预训练是 Next Token Prediction，交叉熵损失、NLLLoss；明白微调本质是在原有分布上偏移，不是从头训练。
3. **梯度与优化基础**
   - 反向传播、计算图；梯度消失/爆炸；权重衰减、学习率、梯度裁剪；AdamW 原理、超参影响；混合精度（FP16/BF16）、梯度累加。
4. **量化基础（现在标配）**
   - 权重量化：GPTQ、AWQ、NF4（QLoRA 核心）；区分权重量化、激活量化；量化带来的误差来源。

## 二、主流微调范式（核心）
市场上基本就这几类，要知道适用场景、优缺点：

### 1. 全参数微调 Full Fine-tune
- 原理：模型全部参数参与更新；
- 代价：显存、算力极高，一般只有大厂大卡集群才会对小/中型基座全调；
- 适用：拥有充足算力、要大幅度改模型能力，极少个人/小公司用。

### 2. SFT 监督微调（最常用）
- 原理：给指令-回答样本，继续做 next-token 预测；区分普通预训练、instruct SFT、多轮对话 SFT；
- 要点：数据格式（chat template 非常重要，Qwen、Llama 各不一样）、mask 掉 prompt 部分只算回答 loss、packing、padding 策略；
- 工具：`trl.SFTTrainer`、Hugging Face Trainer。

### 3. 参数高效微调 PEFT（求职高频）
- LoRA：原理（低秩矩阵分解，只训练 A、B 矩阵）、rank、alpha、dropout、target modules 选择；LoRA 合并、卸载；
- QLoRA：4bit 量化基座 + LoRA，让单卡 24G 甚至 16G 跑 7B/14B 微调；误差来源、NF4 特点；
- 其他：IA3、Adapter、Prefix Tuning，了解对比即可，LoRA 是主力；
- 重点：什么时候选 LoRA，什么时候全量；不同层（attention、MLP）做 LoRA 的效果差异。

### 4. 对齐微调（RLHF 分支，现在岗位越来越看重）
- **RM 奖励模型训练**：偏好数据（回答 A 比 B 好）， pairwise loss；
- **PPO**：旧策略、新策略、优势函数、KL 散度惩罚、价值网络；缺点：不稳定、流程重；
- **DPO / KTO / IPO**：直接偏好优化，不需要单独训练 RM，流程更简单，现在工业界优先；DPO 损失公式、参考模型、β 系数含义；
- **GRPO** ：适合 Agent、工具调用、数学推理，基于规则/外部校验给奖励，是最近热点。

### 5. 其他细分微调
- 多模态微调：LLaVA 类，视觉编码器 + 投影层 + LLM SFT；
- Embedding 微调：对比学习，为 RAG 做领域 embedding（如 Qwen3-Embedding 微调）；
- 持续预训练（Continued Pretraining）：大量领域无标注文本，不是指令，用来灌领域知识。

## 三、数据工程（微调效果瓶颈，很多人忽略）
现在共识：**数据往往比算法更影响效果**。
- 数据清洗：去重、过滤有害/低质、长度过滤、格式校验；
- 标注策略：指令构造、多轮对话构造、偏好数据构造；自构造 + 大模型生成合成数据，以及合成数据风险；
- 数据配比：通用数据、领域数据、对话数据比例；避免灾难性遗忘；
- 数据打包：packing 减少 padding、动态 padding；
- 格式与模板：chat template 统一，训练和推理必须一致，否则效果暴跌；
- 数据质量评估：自动指标 + 人工抽检。

## 四、训练工程技术（落地硬技能）
1. **分布式训练**
   - DDP、FSDP（Hugging Face 大模型标配）；ZeRO 阶段 0~3；
   - 张量并行、流水线并行；多卡、多节点调度；
   - 梯度累积、梯度检查点（gradient checkpointing，省显存，换时间）。
2. **训练框架栈**
   - 基础：Hugging Face Transformers、Datasets、Evaluate；
   - 微调专用：TRL、peft、accelerate；
   - 加速：FlashAttention-2、PagedAttention；
   - 算力调度：torchrun、deepspeed。
3. **超参调优体系**
   - 学习率调度：线性 warmup、cosine 衰减；
   - batch size、epoch：微调一般 epoch 很小，防止过拟合；
   - LoRA rank、alpha、学习率组合；DPO 的 beta；
   - 早停、验证集监控。
4. **显存和性能排障**
   - 显存占用估算；OOM 排查；量化 + 梯度检查点 + FSDP 组合取舍；
   - 训练日志、loss 曲线解读：loss 持续不降、震荡、过拟合信号。

## 五、评估与验证
- 自动指标：Perplexity、BLEU、ROUGE、BERTScore；推理任务用 pass@k、EM/F1（数学、问答）；
- 领域评测集：自建测试集，区分分布内、分布外；
- 人工评估：偏好打分、Case Study；
- 对齐评估：安全、幻觉、指令遵循度；
- 基准：MMLU、GSM8K 等，注意：公开基准只做参考，业务指标优先。

## 六、模型合并、导出、推理上线
- LoRA 合并到基座、分文件保存；
- 导出格式：HF 原生、GGUF、ONNX、TensorRT-LLM；
- 推理优化：KV Cache、PagedAttention、连续批处理；
- 服务化：vLLM、Text Generation Inference；
- 版本管理：基座版本、LoRA 版本、数据版本、训练配置版本（MLflow / wandb）。

## 七、业务配套（面向 Agent / RAG 岗位加分）
很多岗位不是只做“调参跑微调脚本”，而是：
- 判断：什么时候用 RAG，什么时候微调；什么时候两者组合；
- 微调方向：工具调用微调、Function Calling、Agent 规划微调；
- 成本权衡：标注成本、算力成本、推理延迟成本。

## 八、市场分层要求（对照岗位）
- 初级微调工程师：能跑 SFT + LoRA、看懂训练日志、数据清洗、用 vLLM 部署；
- 中级：懂 DPO/QLoRA、FSDP、FlashAttention、数据策略、评估体系，能定位效果差的根因；
- 高级/算法方向：理解 PPO、GRPO、持续预训练、MoE 微调、多模态微调、理论上的分布偏移与遗忘控制。

