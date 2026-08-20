# ai-reimburse-workflow

> **分类**：原创 / AI 打磨 ｜ **文件数**：6 ｜ **仓库目录**：`ai-reimburse-workflow`

## 📌 简介

WorkBuddy 原生 AI 智能报销流水线。用户发送发票图片 → AI 读图提取发票信息 → 写入腾讯文档智能表格数据库 →

## 🎯 适用场景

适用于该技能的能力范围，详见下方「📖 使用说明」。

## 📂 目录结构

```text
  - .gitignore
  - LICENSE
  - README.md
  - SKILL.md
  - _user_meta.json
  - reimburse_config.json
```

## 🚀 安装方法

将本文件夹整体复制到 WorkBuddy 的技能目录即可启用：

```bash
# 用户级（推荐）
cp -r . ~/.workbuddy/skills/ai-reimburse-workflow

# 或项目级
cp -r . <你的项目>/.workbuddy/skills/ai-reimburse-workflow
```

复制完成后，**重启或刷新 WorkBuddy**，即可在对话中用自然语言触发该技能。

## ⚙️ 配置说明

本技能依赖以下配置文件 / 环境变量（源码中已脱敏为占位符，使用前请填入您自己的值）：

- **`reimburse_config.json`**：需要填写 `corpid`、`secret`、`trusted_ip`、`template_id`、`smart_sheet`、`creators`、`approver_config`、`note`

> 填写方式：将 `.env` / `*_config.json` 中的 `your_value_here`、`your_api_key_here` 等占位符替换为您的真实凭据或参数。

## 📖 使用说明（完整规范）

> 以下为该技能的完整说明，涵盖核心能力、工作流程与关键规则，帮助您全面了解其运作方式。

用 WorkBuddy 原生 connector (腾讯文档 + 企业微信 + 乐享知识库) 实现端到端报销自动化。

---

## 🚨 流程铁律：必须严格按步骤执行

**报销涉及真金白银，任何一步都不能跳过、合并或颠倒顺序。**

```
Step 1 → Step 2 → Step 3 → Step 4 → Step 5 → Step 6
 读取      提取      确认     写表     提交     回写
```

| 规则 | 说明 |
|------|------|
| 不可跳步 | 6 步必须全部执行，缺一不可 |
| 不可合并 | 每步独立完成，确认后再进入下一步 |
| Step 3 不可省略 | 用户确认识别结果是强制步骤，提交前必须展示 |
| Step 5a 不可省略 | 每次提交前必须调用 `gettemplatedetail` 获取实时选项 |
| 报销人逐笔指定 | 发起人 `creator_userid` 按「本笔实际报销人」填，从 `creators` 名单选或临时输入，**绝不可写死**；每人须已在应用可见范围 |
| 分类不可混 | 同一审批单只能有一种报销类型，不同报销类型必须拆单 |
| 极简文案 | 主题和描述使用最简形式（如「打车费」「家具」「福利费」），不加服务商名、金额、起终点等冗余信息 |

---

## 🔧 首次使用：互动配置流程

**Skill 首次被触发时，AI 会逐项引导用户完成配置。** 配置数据保存到本地 `reimburse_config.json`，后续使用自动读取，无需重复配置。

### 配置引导流程

当检测到 `reimburse_config.json` 不存在或缺失关键字段时，按以下步骤引导用户：

---

### 配置项清单（首次使用）

**已经预配置好的（同事无需操作）：**
| 配置项 | 说明 |
|-------|------|
| ✅ CorpID | 同一家企业共用 |
| ✅ Secret | 同一个自建应用 |
| ✅ 审批模板ID | 同一模板 |
| ✅ 智能表格 file_id/sheet_id | 统一写入 |
| ✅ 报销类型/费用类型选项映射 | 从模板 API 自动获取 |

**同事首次使用需要提供的：**
| # | 需要提供 | 说明 |
|:-:|---------|------|
| 1️⃣ | **你的UserID** | 企业微信通讯录里的唯一标识 |
| 2️⃣ | **审批人UserID** | 报销找谁审批，或选择"用模板默认流程" |
| 3️⃣ | **抄送人UserID（可选）** | 如需抄送财务人员 |
| 4️⃣ | **应用可见范围** | 去企微后台把同事加到应用可见范围 |
| 5️⃣ | **可信IP** | 去企微后台添加服务器IP到白名单 |

### 引导话术模板

AI 按以下步骤逐一询问用户，接收到信息后立即写入 config.json：

**第1步：介绍已配置项**
> "报销 Skill 已预配置好企业信息（CorpID、Secret、审批模板、智能表格），无需重复配置。
> 现在只需要补充报销人名单等少量信息，大概3步就好。"

**第2步：建立报销人名单（creators）**
> "这个报销 Skill 会帮**多位同事**代报销。请把所有可能报销的同事 **UserID** 列给我（如 your_userid_here、your_name_here），我来维护一份 `creators` 名单。
> ⚠️ 名单里每个人都要先在企微后台「应用管理 → 对应自建应用 → 可见范围」里加进去，否则提交会失败。"

> 收到后：→ 写入 `creators` 数组（结构：`[{"userid":"...","name":"..."}]`）
> 对名单里每个 userid 做存在性 + 可见范围预校验，发现不在可见范围的，提示去后台添加。

**第2.5步：每笔报销指定报销人（关键，不可省略）**
> 每次真正提交前，先问："这笔报销是 **谁** 的？"
> - 从 `creators` 名单快速选；
> - 名单外的人，直接报 UserID 即可（临时使用，不强制入库）。
> 选定后作为 `creator_userid` 提交，**绝不可写死为固定 UserID**。

**第3步：询问审批人**
> "报销审批人怎么设置？
> - 模板默认流程 → `use_template_approver=1`
> - 指定审批人 → 告诉我审批人的 userid
> - 沿用当前配置（如 your_userid_here 自审）→ 直接复制现有配置"
>
> 收到后：→ 写入 `approver_config`

**第4步：询问抄送人（可选）**
> "需要抄送财务人员吗？不需要的话直接回复「不需要」"

**第5步：可信IP提醒**
> "请把**运行报销脚本机器的出口公网 IP** 添加到企业微信管理后台 → 我的企业 → 安全与管理 → 企业可信IP。
> 当前环境已验证可用的出口 IP 为：`your_trusted_ip_here`（若还有其他运行环境，把对应出口 IP 也加上）。
>
> 添加后回复「好了」"

**第6步：验证**
> 主动调用企微 gettoken 验证 → 检查智能表格可写入 → 提示用户：
> "配置完成！现在可以发一张票据给我测试完整流程。"

---

## ⚠️ 核心铁律：只录入真实数据，绝不猜测

**报销涉及真金白银，数据必须100%来自原始票据，一个字都不能编。**

在任何环节（提取、填写、提交）中：
- ✅ 必须从发票/行程单原始文件中逐字提取
- ✅ PDF 用 pypdf 提取文本；图片用 Read 工具逐行识读
- ✅ 金额、日期、起终点、服务商等字段必须与原件一字不差
- ❌ 禁止根据文件名推测内容
- ❌ 禁止根据"常识"补全缺失信息（如推测目的地）
- ❌ 禁止用相似或近似值替代真实值

**反面案例**：行程单实际终点是「龙岗天安数码城3栋产业楼A座」，却被填成了「深圳宝安国际机场」——这就是根据印象猜测而非读取原文的后果。

## ✅ 分类审核清单（提交前必查）

**每次提交前，必须逐项自查，全部通过才能提交：**

### 1. 费用类型匹配检查
```
⚠️ 报销类型（审批单级别）和费用类型（明细行级别）必须从模板 API 实时获取，禁止凭印象使用。

费用归类速查（报销类型 → 费用类型）：
- 打车 → 交通费 → 的士费
- 高速费 → 交通费 → 通行费
- 家具 → 办公费 → 家具
- 桶装水/抽纸/瓷砖胶 → 办公费 → 办公耗材
- 招牌/广告/印刷 → 办公费 → 装修/广告
- 快递 → 快递费 → 快递物流费
- 员工福利（粽子/苹果） → 餐饮福利费 → 福利费
- 餐饮招待 → 招待费 → 餐饮费
- 云服务 → IT服务费 → 云服务费
```
**关键规则：同一个审批单只能有一种「报销类型」，不同报销类型必须拆单。**

### 2. 费用描述一致性检查
```
- 打车费 → 描述写「打车费」（不加服务商名）
- 其他类别 → 描述写对应类别名（如「办公费」「快递费」）
```

### 3. 附件数量检查
```
- 企微限制：单个审批单最多附6个文件
- 拆分优先级：报销类型一致 > 文件数量 ≤6
- 同报销类型内若超过6个文件 → 按 6+n 拆单
- 不同报销类型必须拆单，不能混放
```

### 4. 提交前最后核对
```
- [ ] 每笔金额是否与发票一致？
- [ ] 费用类型是否正确？（逐项对照第1条清单）
- [ ] 附件是否≤6个？
- [ ] 审批人是否正确？
- [ ] 文案是否简洁一致？
```

## 🧠 用户偏好记录

**每次报销完成后，记录用户的偏好习惯。** 后续自动遵循：

| 偏好 | your_userid_here 的设置 |
|------|---------------|
| 报销主题风格 | **极致简洁**：所有打车报销统一写「打车费」（不带金额），如主题=「打车费」，描述=「打车费」 |
| 费用描述 | 直接写「打车费」，不加服务商名称、起终点等细节 |
| 部门 | 不需要填写 |
| 智能表格备注 | 简洁格式：`打车费 金额 \| 发票号` |

---

## 首次启动检测（自动执行）

**每次触发 skill 时，AI 首先执行此检查：**

```
检查是否有 reimburse_config.json 文件
```

| 情况 | 行为 |
|------|------|
| 文件存在 | 读取配置，进入正常报销流程 |
| 文件不存在 | 进入上方「互动配置流程」，逐项引导用户填写 |

配置文件查找顺序：
1. `~/.workbuddy/skills/ai-reimburse-workflow/reimburse_config.json`
2. `(当前工作目录)/reimburse_config.json`
3. `scripts/reimburse_config.json`

找到任意一个即加载。

---

## 核心流程（6步，含强制验证）

### Step 1: 原始文件读取（严格）

根据文件类型和实际情况选择提取方式，**必须逐级降级尝试，直到成功提取文字**：

**批量文件读取最佳实践**：
> 当一次报销有 ≥3 个文件时，按以下流程批量处理：
> 1. 先用 `ls` 列出所有文件，按文件名快速预判报销类型
> 2. 将所有 PDF 文件路径写入 Python 脚本，用 `glob` 遍历 + pypdf 批量提取
> 3. **⚠️ 提取结果必须写入 UTF-8 文件**（不要直接 `print` 到 stdout），避免 Windows GBK 编码错误：
```python
# ✅ 正确做法：写入 UTF-8 文件
out_path = 'extracted_texts.txt'
with open(out_path, 'w', encoding='utf-8') as out:
    for f in files:
        out.write(f'===== {os.path.basename(f)} =====\n')
        try:
            text = PdfReader(f).pages[0].extract_text()
            out.write(text + '\n\n')
        except Exception as e:
            out.write(f'[ERROR: {e}]\n\n')  # 记录错误信息用于排查
# 然后用 Read 工具读取 extracted_texts.txt 供 AI 分析

# ❌ 错误做法：直接 print 到 stdout
# Windows Git Bash 下 print 中文会导致 GBK 编码崩溃，输出乱码
```
4. 提取完成后用 Read 工具读取 `extracted_texts.txt` 分析所有数据
5. 对于报错的 PDF，逐个检查是否需要降级方案

**电子 PDF（文字层）**：
```python
from pypdf import PdfReader
reader = PdfReader('发票文件路径')
for page in reader.pages:
    text = page.extract_text()
    if text:
        print(text)
```

**⚠️ pypdf 常见报错及处理：**

| 报错 | 原因 | 解决 |
|------|------|------|
| `[NO TEXT]` 返回空 | PDF 是扫描件/图片，无文字层 | 按下方「扫描件 PDF」流程处理 |
| `Could not read Boolean object` | pypdf 内部解析 bug，无法处理某些 PDF 对象 | ① 优先让用户提供发票截图/图片版本；② 如果用户只有 PDF，用 pikepdf 提取嵌入图片；③ 或尝试 pdfminer.six 作为替代提取工具 |
| `'gbk' codec can't encode character` | Windows 控制台默认 GBK 编码无法处理 ¥/汉字等字符 | **见上方「批量文件读取最佳实践」第 3 条**：输出到 UTF-8 文件而非 print |

**扫描件 PDF（无文字层，pypdf 报错或返回空）**：
```python
# 降级方案1：用 pikepdf 提取嵌入图片
import pikepdf
pdf = pikepdf.open('文件路径')
for name, obj in pdf.pages[0].images.items():
    raw = obj.read_raw_bytes()
    # 判断图片格式并保存
    obj_attrs = obj
    width, height = int(obj.Width), int(obj.Height)
    if len(raw) == width * height * 3:  # RGB raw
        from PIL import Image
        Image.frombytes('RGB', (width, height), raw).save('extracted.png')
    # 然后用下面的「图片文件」方法识别

# 降级方案2：用 pdfminer.six 尝试
from pdfminer.high_level import extract_text
text = extract_text('文件路径')
```

**图片文件**（JPG/PNG/截图）：
- **优先方案**：用 Read 工具直接打开图片，AI 视觉逐行识别
- **降级方案**：如果 Read 工具不可用（模型不支持图片），则：
  1. 通过 `workbuddy_marketplace_skill` 搜索并安装 OCR 类 Skill（如 `tencentcloud-ocr`）
  2. 如果 OCR Skill 依赖外部 API 密钥（如腾讯云 SecretId），告知用户配置
  3. 如果上述方案都不可行，将图片列在确认清单中标注「❓ 待手动确认」，让用户提供关键字段

**⚠️ 同笔费用多个文件的处理**：
- 打车票据：通常同时有「电子发票.pdf」和「电子行程单.pdf」。发票是必备附件，行程单是辅助参考（用于确认起终点/服务商信息）。**两者都作为附件上传**。
- 高速费：通常同时有「发票.pdf」和「通行单.pdf」。两者都上传。
- 快递费：通常同时有「发票.pdf」和「运单明细.pdf」。两者都上传。
- 多文件以金额和发票号码为关联依据，同一发票号码 = 同一笔费用。

**⚠️ 单份 PDF 含多张发票**：
- 某份 PDF 可能包含多张电子发票（如淘宝/天猫商家合一单付开多张票）。这种 PDF 在附件计数中**算 1 个文件**。
- 提取时要将所有发票的金额累加得出总金额，每张发票的号码都记录到备注中。

**关键原则**：
- 不要只看关键字段，要通读全文
- 如果有模糊不清的地方，必须告知用户确认
- 所有降级方案都失败后才能标记为「待手动确认」

### Step 2: 字段逐项提取（严格）

从原始文件文本中，逐字段提取并记录来源行：

| 字段 | 行程单/打车票 | 增值税发票 | 提取规则 |
|------|-------------|-----------|---------|
| 金额 | 「合计XXX元」 | 「价税合计」 | 按原件数字，不四舍五入 |
| 日期 | 「行程时间」或「上车时间」 | 「开票日期」 | 按原件格式 |
| 服务商/销售方 | 「服务商」列 | 「销售方名称」 | 按原件全称 |
| 起点 | 「起点」列 | — | 按原件完整地址 |
| 终点 | 「终点」列 | — | 按原件完整地址 |
| 发票号码 | — | 「发票号码」 | 20位数字 |
| 费用类别 | 根据服务商/用途推断 | 根据货物名称推断 | 映射到审批模板选项 |

提取完成后，逐字段标注来源行号，供校验。

### Step 3: 识别结果确认（必须）

**在提交审批之前，必须将提取结果完整展示给用户确认。**

**单张/少量发票（≤5张）：** 逐项展示每张发票的详情：

```
📋 识别结果确认：
- 金额：¥144.98（来源：行程单第6行"合计144.98元"）
- 日期：2026-06-25（来源：第5行"行程时间：2026-06-25"）
- 服务商：喜行约车（来源：第6行"服务商"列）
- 起点：东莞理工学院(西门)（来源：第6行"起点"列）
- 终点：龙岗天安数码城3栋产业楼A座（来源：第6行"终点"列）

以上信息是否准确？提交后将无法撤回。
```

**批量发票（≥6张）：** 用汇总表格展示，按「报销类型 → 拆单」展示：

```
📋 识别结果确认（共 N 个审批单）

| 报销单 | 报销类型 | 费用明细 | 金额 | 开票日期 | 发票号 |
|--------|---------|---------|------|---------|-------|
| 单1：交通费 | 交通费 | 900出行 → 24.72 | 24.72 | ... | ... |
| ... | ... | ... | ... | ... | ... |

拆单说明：
- 交通费（6张）+ 办公费（10张，拆2单）+ ... = 6个审批单
- 所有报销单附件均 ≤ 6 个
```

**⚠️ 表格附件计数规则：** 同一PDF含多张发票（如淘宝多票合一）计为1个附件；发票+行程单虽同属一笔，但各算1个附件。

**用户确认后才能进入下一步。没有例外。**

### Step 4: 写入腾讯文档智能表格

使用 `mcp__tencent-docs__smartsheet.add_records` 写入报销记录。

数据库 file_id: `你的智能表格file_id`，sheet_id: `你的工作表ID`

字段结构：

| 字段 | 类型 | 说明 |
|------|------|------|
| 报销编号 | autoNumber | 自动生成 |
| 报销人 | text | 用户姓名 |
| 报销类型 | singleSelect | 日常报销/差旅报销 |
| 金额 | currency | CNY，2位小数 |
| 发票数量 | number | 整数 |
| 部门 | text | 所在部门 |
| 状态 | singleSelect | 草稿/已提交/已审批/已驳回 |
| 提交时间 | dateTime | yyyy-mm-dd hh:mm |
| 备注 | text | 报销说明（包含起终点等摘要） |
| 审批单链接 | url | 企微审批文档链接 |

### Step 5: 通过企业微信 API 提交真实审批

使用 Python + `urllib` 调用企微 `/cgi-bin/oa/applyevent` API。

**提交前再次核对：审批单中的每一条数据是否与原件一致。**

#### 5a. ⚠️ 获取模板选项（必须，每次提交前执行）

**提交前必须先调用 `gettemplatedetail` API 获取模板的报销类型和费用类型 options，禁止使用硬编码或缓存的 key 值。**

```python
import urllib.request, json

def get_template_options(token, template_id):
    url = f'https://qyapi.weixin.qq.com/cgi-bin/oa/gettemplatedetail?access_token={token}'
    payload = json.dumps({'template_id': template_id}).encode('utf-8')
    req = urllib.request.Request(url, data=payload, headers={'Content-Type': 'application/json'})
    resp = json.loads(urllib.request.urlopen(req).read())
    
    tc = resp['template_content']
    result = {'expense_types': {}, 'cost_types': {}}
    for ctrl in tc['controls']:
        prop = ctrl['property']
        # 报销类型 Selector
        if prop['control'] == 'Selector':
            for opt in ctrl['config']['selector']['options']:
                text = opt['value'][0]['text']
                result['expense_types'][text] = opt['key']
        # 费用明细 Table → 费用类型 Selector
        elif prop['control'] == 'Table':
            for child in ctrl['config']['table']['children']:
                if child['property']['control'] == 'Selector':
                    for opt in child['config']['selector']['options']:
                        text = opt['value'][0]['text']
                        result['cost_types'][text] = opt['key']
    return result

# 使用示例：
opts = get_template_options(TOKEN, TEMPLATE_ID)
# opts['expense_types'] = {'差旅费': 'option-xxx', '交通费': 'option-xxx', ...}
# opts['cost_types'] = {'的士费': 'option-xxx', '通行费': 'option-xxx', ...}
```

#### 5b. 上传附件（如有）

```python
import urllib.request, json, os

def upload_file(token, filepath):
    """上传PDF到企微临时素材，返回media_id（3天内有效）"""
    filename = os.path.basename(filepath)
    boundary = '----Boundary7MA4YWxkTrZu0gW'
    body = []
    body.append(f'--{boundary}'.encode())
    body.append(f'Content-Disposition: form-data; name="media"; filename="{filename}"'.encode())
    body.append(b'Content-Type: application/pdf')
    body.append(b'')
    with open(filepath, 'rb') as f:
        body.append(f.read())
    body.append(f'\r\n--{boundary}--\r\n'.encode())
    body_data = b'\r\n'.join(body)

    url = f'https://qyapi.weixin.qq.com/cgi-bin/media/upload?access_token={token}&type=file'
    req = urllib.request.Request(url, data=body_data)
    req.add_header('Content-Type', f'multipart/form-data; boundary={boundary}')
    resp = json.loads(urllib.request.urlopen(req).read())
    return resp  # {"errcode":0,"media_id":"xxx","created_at":"..."}
```

#### 5c. 提交审批（含附件）

```python
import json, urllib.request

TOKEN = '（通过 corpid + secret 获取）'
TEMPLATE_ID = '你的审批模板ID'
# ⚠️ 报销人(creator_userid)必须按「本笔报销的实际报销人」填：从 creators 名单选或临时指定，绝不可写死为固定 UserID
# 提交前必须确认该 creator_userid 已在自建应用可见范围内，否则报 301025 creator_userid not in app visiable range
CREATOR = '（本笔报销实际报销人的 UserID，如 your_userid_here / your_name_here / 其他）'

# ===== 审批人配置（来自 config.json 的 approver_config）=====
# 直接展开 config 中保存的配置即可

# ===== 费用类型 key（来自 Step 5a get_template_options 返回值）=====
# 所有 option key 必须来自 opts['expense_types'] 和 opts['cost_types']，禁止硬编码

payload = json.dumps({
    'creator_userid': CREATOR,
    'template_id': TEMPLATE_ID,
    **APPROVER_CONFIG,
    'apply_data': {
        'contents': [
            # 报销类型（key 来自 opts['expense_types']）
            {'control': 'Selector', 'id': 'item-1503317593875',
             'value': {'selector': {'type': 'single', 'options': [{'key': expense_key}]}}},
            # 报销主题（极简文案，如「打车费」「家具」）
            {'control': 'Text', 'id': 'item-1503317835288',
             'value': {'text': '主题文字'}},
            # 费用明细（Table）
            {'control': 'Table', 'id': 'item-1503317853434',
             'value': {'children': [
                 {'list': [
                     {'control': 'Selector', 'id': 'item-1503317870534',
                      'value': {'selector': {'type': 'single', 'options': [{'key': cost_key}]}}},
                     {'control': 'Date', 'id': 'item-1503317973968',
                      'value': {'date': {'type': 'day', 's_timestamp': 'UNIX_TIMESTAMP_STRING'}}},
                     {'control': 'Money', 'id': 'item-1503317989302',
                      'value': {'new_money': '金额字符串'}},
                     {'control': 'Textarea', 'id': 'item-1503318001306',
                      'value': {'text': '费用描述'}},
                     {'control': 'File', 'id': 'item-1503385054053',
                      'value': {'files': [{'file_id': 'media_id'}]}}
                 ]}
             ]}}
        ]
    },
    'summary_list': [{'summary_info': [{'text': '摘要文字', 'lang': 'zh_CN'}]}]
}, ensure_ascii=False)

result = json.loads(urllib.request.urlopen(
    urllib.request.Request(
        f'https://qyapi.weixin.qq.com/cgi-bin/oa/applyevent?access_token={TOKEN}',
        data=payload.encode('utf-8'),
        headers={'Content-Type': 'application/json'})
).read())
# 成功: {"errcode": 0, "errmsg": "ok", "sp_no": "20260626XXXX"}
```

**⚠️ 格式踩坑记录（不可违反）：**
- **⚠️ 报销类型不可混单**：同一个审批单只能使用一种「报销类型」，不同报销类型的费用必须拆分为多个审批单。拆分优先级：报销类型一致 > 文件数量 ≤6。不能为了省单数把不同报销类型塞进同一个审批单。
- **文案简洁原则**：报销主题和费用描述用最简形式，如「打车费」而非「900出行行程报销 24.72元」。已记录的偏好自动遵循。
- **企微附件限制**：单个审批单最多附 **6个文件**（media_num ≤ 6）。超过6个附件需拆分为多个审批单提交。
- **Money 控件 key 是 `new_money`（不是 `money`），值必须是字符串**。实测该模板中单位为「元」，如 `17.60元 → "17.60"`。**注意：若传 "1760" 会被直接解析为 1760 元，而不是 17.60 元。** 接口不会报错，务必按实际模板验证。
- **Date 控件 `s_timestamp` 必须是字符串形式的秒级 Unix 时间戳**（如 `"1776182400"` = 2026-04-15 北京时间 0 点），不能传 `"2026-04-15"` 这类日期字符串。
- **🔴 Table（明细表）的值键名必须是 `children`，不是 `table`！** 正确结构：`{"control":"Table","value":{"children":[{"list":[...子控件...]}]}}`。若误用 `"table"`，`applyevent` 返回 `errcode=0` 但**整张明细表不会被写入**，费用金额空 → 建立在金额列上的「总费用金额」统计字段求和 = **0**。这是最隐蔽的静默坑（接口不报错，只有审批单里能看到 0 元）。
- **🔴 File（附件）的值键名必须是 `files`，不是 `file`！** 正确结构：`{"control":"File","value":{"files":[{"file_id":"media_id"}]}}`。误用 `"file"` 会导致附件静默丢失。
- Table 的 children list 中必须包含模板的所有子控件，包括 File。
- **多行 Table：每行必须是一个独立的 `{'list': [...]}`**，不能把所有行合并到一个 list 中（否则报 301025 repeated child control）。
- **File 控件上传附件**：先用企微 media 上传 API 获取 media_id，然后在审批数据中用 `{"file_id": "media_id值"}`（字段名是 `file_id`！）。
- **🔴 腾讯文档智能表格「回写」是追加模型，不是覆盖模型**：`add_records` 每次都新增一行，旧行不会变。要更新同一笔报销的已有行，必须用 `update_records` 并指定该行的 `record_id`。技能须在本笔报销首次写入时保存 record_id（建议落到 `reimburse_tracker.json`，结构 `{sp_no: record_id}`），后续修改/重提时调用 `update_records` 覆盖该行，而非再次 `add_records`。
- **审批人userid** 不是手机号/姓名，是通讯录唯一标识；`use_template_approver=1` 和 `approver` 不能同时存在
- 接口地址是 `/oa/applyevent`，频率限制 600次/分钟
- **所有用户可见文本（摘要、描述）必须与原件一致，不能自己发挥**
- **审批提交的所有字段内容必须使用中文**，不能用英文绕开GBK编码问题

---

## 🧪 批量报销实战经验（持续更新）

### 场景：28 文件（PDF + JPG + PNG 混合）批量报销

**问题 1：Windows Git Bash 环境下 Python stdout GBK 崩溃**
- 现象：在 Windows Git Bash 中运行 Python 脚本，`print()` 输出含 ¥ 符号和中文的发票文本时，触发 `'gbk' codec can't encode character` 错误，大量发票文本输出乱码
- 根因：Git Bash 的 stdout 默认使用系统 GBK 编码，无法编码 ¥（\xa5）和某些生僻汉字
- 解决：**所有提取结果写入 UTF-8 文件**（`open(path, 'w', encoding='utf-8')`），然后用 Read 工具读取文件供 AI 分析。已编入 Step 1「批量文件读取最佳实践」第 3 条。
- ⚠️ 此问题在纯 Windows cmd/PowerShell 中也可能出现，统一方案是输出到文件。

**问题 2：pypdf 对某些 PDF 报 `Could not read Boolean object`**
- 现象：`办公桌椅+会议桌椅4907.14元.pdf` 使用 pypdf 的 `PdfReader` 时报错，无法提取文本
- 根因：pypdf 内部解析 bug，无法处理 PDF 中的某些 Boolean 类型对象（可能是 PDF 生成软件不规范导致）
- 解决：该发票用户同时提供了 `_extracted_办公桌椅4907.png` 截图版本，改用 Read 工具直接识别图片。如果用户没有图片版本，需要降级到 pikepdf 提取嵌入图片或 pdfminer.six 尝试。
- 已编入 Step 1「pypdf 常见报错及处理」表格。

**问题 3：批量文件分类与拆单计算**
- 现象：28 个文件涉及打车、高速、家具、办公耗材、广告、快递、福利、IT 服务 8 种费用类型，附件限制 6 个/单
- 解决套路：
  1. 先按「报销类型」分组（交通费/办公费/快递费/餐饮福利费/IT服务费）
  2. 每个报销类型内检查附件数（≤6 → 直接一单；>6 → 拆单）
  3. 办公费 10 个附件 → 拆为 2 单（家具+广告 5 个 / 耗材+印刷 4 个）
  4. 最终：23 张发票 → 6 个审批单，全部符合附件限制
- 确认展示格式：用 Markdown 表格按「报销单 → 报销类型 → 明细 → 金额 → 日期 → 发票号」汇总展示

**问题 4：同笔费用多文件关联识别**
- 打车：每组都有「发票.pdf」+「行程单.pdf」，以金额和行程时间关联
- 高速费：「发票.pdf」+「通行单.pdf」，以发票号码关联
- 快递费：「发票.pdf」+「运单明细.pdf」，以发票号码关联（26957000000175726389）
- 处理：**发票和辅助文件都作为附件上传**，费用信息以发票为准，行程单/通行单用于交叉校验起终点/出入口站

**问题 5：单份 PDF 含多张发票**
- 11人粽子722.9元.pdf：包含 8 张淘宝发票（不同卖家），每张价税合计约 50-70 元，累加 = 722.9 元
- 12人苹果555.8元.pdf：包含 12 张发票，累加 = 555.8 元
- 名片+项目资料装订成册60元.pdf：包含 2 张发票（40 元 + 20 元）
- 处理：附件计数按 PDF 文件数（1 个），金额取价税合计累加值，发票号码在备注中逐张记录

### Step 6: 回归腾讯文档数据库

审批提交成功后：
- 用 `smartsheet.update_records` 更新状态为"已提交"并写入 sp_no
- 备注字段写入行程摘要（起点→终点、服务商等原文件信息）

---

## 完整执行示例

用户说：
> "帮我报销这张发票"（附 PDF）

执行流程：
1. **读取文件** → pypdf/Read/pikepdf 提取全文（见 Step 1 降级策略）
2. **逐字段提取并标注来源** → 展示给用户确认（Step 3 不可省略）
3. **用户确认通过** → 才能进入下一步
4. **调用 gettemplatedetail** → 实时获取报销类型/费用类型 option keys（Step 5a）
5. **smartsheet.add_records** → 写入草稿记录（Step 4）
6. **上传文件 + 提交审批** → 获取 sp_no（Step 5b/5c）
7. **smartsheet.update_records** → 写回状态 + sp_no + 备注（Step 6）
8. 返回：审批单号汇总

---

## 关键资源

- 腾讯文档智能表格：`（你的智能表格链接）`
  - file_id: `你的file_id`, sheet_id: `你的sheet_id`
- 企业微信审批模板 ID: `你的template_id`
- Corpid: `你的corpid`, 报销人(creator_userid): `每笔报销实际报销人的 UserID（从 creators 名单选或临时输入）`
- API: `POST /cgi-bin/oa/applyevent`
- **⚠️ 模板选项必须实时获取，禁止硬编码！提交前必须调用：**
  ```python
  POST /cgi-bin/oa/gettemplatedetail  # 传入 template_id，从返回的 config.selector.options 中获取所有 key/text 映射
  ```
  - 报销类型（顶层 Selector `item-1503317593875`）→ 从 `controls[].config.selector.options[]` 获取
  - 费用类型（Table 子控件 Selector `item-1503317870534`）→ 从 `controls[].config.table.children[].config.selector.options[]` 获取
  - **每次报销都重新调用**，因为模板可能被管理员修改，缓存会过时。
  - 获取到 options 后，根据 `value[].text`（中文）匹配费用，使用对应的 `key` 提交。

## 💡 命令示例

```bash
Step 1 → Step 2 → Step 3 → Step 4 → Step 5 → Step 6
 读取      提取      确认     写表     提交     回写
```

```bash
⚠️ 报销类型（审批单级别）和费用类型（明细行级别）必须从模板 API 实时获取，禁止凭印象使用。

费用归类速查（报销类型 → 费用类型）：
- 打车 → 交通费 → 的士费
- 高速费 → 交通费 → 通行费
- 家具 → 办公费 → 家具
- 桶装水/抽纸/瓷砖胶 → 办公费 → 办公耗材
- 招牌/广告/印刷 → 办公费 → 装修/广告
- 快递 → 快递费 → 快递物流费
- 员工福利（粽子/苹果） → 餐饮福利费 → 福利费
- 餐饮招待 → 招待费 → 餐饮费
- 云服务 → IT服务费 → 云服务费
```

```bash
- 打车费 → 描述写「打车费」（不加服务商名）
- 其他类别 → 描述写对应类别名（如「办公费」「快递费」）
```

```bash
- 企微限制：单个审批单最多附6个文件
- 拆分优先级：报销类型一致 > 文件数量 ≤6
- 同报销类型内若超过6个文件 → 按 6+n 拆单
- 不同报销类型必须拆单，不能混放
```

```bash
- [ ] 每笔金额是否与发票一致？
- [ ] 费用类型是否正确？（逐项对照第1条清单）
- [ ] 附件是否≤6个？
- [ ] 审批人是否正确？
- [ ] 文案是否简洁一致？
```

```bash
检查是否有 reimburse_config.json 文件
```

```bash
4. 提取完成后用 Read 工具读取 `extracted_texts.txt` 分析所有数据
5. 对于报错的 PDF，逐个检查是否需要降级方案

**电子 PDF（文字层）**：
```

```bash
**⚠️ pypdf 常见报错及处理：**

| 报错 | 原因 | 解决 |
|------|------|------|
| `[NO TEXT]` 返回空 | PDF 是扫描件/图片，无文字层 | 按下方「扫描件 PDF」流程处理 |
| `Could not read Boolean object` | pypdf 内部解析 bug，无法处理某些 PDF 对象 | ① 优先让用户提供发票截图/图片版本；② 如果用户只有 PDF，用 pikepdf 提取嵌入图片；③ 或尝试 pdfminer.six 作为替代提取工具 |
| `'gbk' codec can't encode character` | Windows 控制台默认 GBK 编码无法处理 ¥/汉字等字符 | **见上方「批量文件读取最佳实践」第 3 条**：输出到 UTF-8 文件而非 print |

**扫描件 PDF（无文字层，pypdf 报错或返回空）**：
```

## ⚠️ 注意事项

- 本技能从本地 WorkBuddy 环境导出，**所有真实密钥 / 凭据 / 个人数据均已脱敏为占位符**，重新使用前请配置您自己的 Key。
- 如为原创技能，可自由使用、修改与再分发；若对外分享请保留作者与来源信息。
- 技能提供的是自动化辅助能力，不替代专业判断；涉及交易、法律、医疗等高风险场景请谨慎并自担风险。

## 📄 许可证

MIT License —— 详见仓库内 `LICENSE` 文件。
