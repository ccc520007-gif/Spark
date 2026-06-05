# AI 小说转剧本工具 YAML Schema 说明

## 1. 设计目标

本 Schema 用于描述“小说文本转换后的结构化剧本初稿”。它的目标不是直接生成最终拍摄剧本，而是把小说中的人物、场景、剧情节点、对白、动作、音效和道具线索整理成可编辑的 YAML 数据，方便作者继续修改、扩写和二次创作。

该 Schema 重点解决三个问题：

1. 将小说中分散的信息结构化，避免人物、地点和剧情线索混在一起。
2. 让剧本内容可以被机器读取，后续可用于校验、导出、分镜、配音或协作编辑。
3. 保留小说原章节来源，方便作者追溯每一场戏来自原文的哪一部分。

## 2. 顶层结构

```yaml
schema_version: "1.0"
project: {}
characters: []
locations: []
script:
  acts: []
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `schema_version` | string | 是 | Schema 版本号，便于后续升级格式。 |
| `project` | object | 是 | 项目基本信息，包括标题、来源类型、目标格式和一句话故事简介。 |
| `characters` | array | 是 | 人物表，集中记录角色身份、目标和描述。 |
| `locations` | array | 是 | 场景表，集中记录故事发生地点。 |
| `script` | object | 是 | 剧本主体，包含幕结构和具体场次。 |

## 3. project 项目字段

```yaml
project:
  title: "雨夜来信"
  source_type: "novel"
  target_format: "screenplay"
  genre: ["都市", "悬疑"]
  logline: "书店老板林夏收到神秘来信，与调查哥哥失踪案的周野联手，追查三年前南桥码头失踪事件背后的秘密交易。"
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `title` | string | 是 | 剧本标题，通常来自小说标题或 AI 生成标题。 |
| `source_type` | string | 是 | 原始内容类型，本项目固定为 `novel`。 |
| `target_format` | string | 是 | 输出目标格式，例如 `screenplay`。 |
| `genre` | array | 否 | 类型标签，例如悬疑、都市、古风、喜剧。 |
| `logline` | string | 是 | 一句话故事简介，用于快速理解核心冲突。 |

## 4. characters 人物字段

```yaml
characters:
  - id: "char_linxia"
    name: "林夏"
    role: "protagonist"
    description: "旧书店老板，父亲林远山三年前失踪。"
    goal: "找到父亲失踪的真相。"
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 人物唯一标识，用于在场次和对白中引用。 |
| `name` | string | 是 | 人物显示名称。 |
| `role` | string | 是 | 人物功能，例如主角、配角、反派、失踪人物。 |
| `description` | string | 是 | 人物背景、性格和关键信息。 |
| `goal` | string | 否 | 人物在故事中的目标或动机。 |

### 设计原因

小说中人物信息经常分散在不同章节里。如果每场戏都直接写人物名称，后续修改角色名称、身份或动机时会很麻烦。因此 Schema 使用 `id` 建立统一人物表，再在场次中引用人物 `id`，这样更适合编辑和程序处理。

## 5. locations 场景字段

```yaml
locations:
  - id: "loc_bookstore"
    name: "旧书店"
    type: "interior"
    description: "林夏经营的旧书店，二楼靠窗，夜晚安静压抑。"
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `id` | string | 是 | 场景唯一标识，用于在场次中引用。 |
| `name` | string | 是 | 场景名称。 |
| `type` | string | 是 | 场景类型，例如 `interior` 室内、`exterior` 室外。 |
| `description` | string | 否 | 场景氛围、视觉特点和叙事功能。 |

### 设计原因

剧本创作需要频繁处理场景变化。把地点单独抽成 `locations`，可以让作者快速看到全剧需要哪些场景，也方便后续做拍摄计划、分镜设计或场景成本评估。

## 6. script 剧本主体

```yaml
script:
  acts:
    - act_id: "act_1"
      title: "神秘来信"
      purpose: "引出林夏父亲失踪案和南桥码头线索。"
      scenes: []
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `acts` | array | 是 | 幕结构列表。每一幕包含多个场次。 |
| `act_id` | string | 是 | 幕的唯一标识。 |
| `title` | string | 是 | 幕标题。 |
| `purpose` | string | 否 | 该幕在叙事中的作用。 |
| `scenes` | array | 是 | 该幕下的场次列表。 |

### 设计原因

小说章节不一定等于剧本结构。剧本更关注冲突推进和场景调度，所以 Schema 使用“幕 - 场次”的结构，让 AI 可以把小说内容重新组织为更适合演出的剧本结构。

## 7. scenes 场次字段

```yaml
scenes:
  - scene_id: "scene_1_1"
    source_chapter: "第一章：雨夜来信"
    location_id: "loc_bookstore"
    time: "夜晚"
    characters: ["char_linxia"]
    summary: "林夏在雨夜收到一封匿名来信。"
    beats:
      - "林夏准备关店。"
      - "匿名信被塞进门缝。"
    screenplay: []
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `scene_id` | string | 是 | 场次唯一标识。 |
| `source_chapter` | string | 是 | 场次对应的原小说章节。 |
| `location_id` | string | 是 | 场景地点，对应 `locations.id`。 |
| `time` | string | 否 | 场次发生时间，例如夜晚、清晨、三天后。 |
| `characters` | array | 是 | 出场人物，对应 `characters.id`。 |
| `summary` | string | 是 | 场次概要。 |
| `beats` | array | 否 | 场次内的剧情节拍。 |
| `screenplay` | array | 是 | 具体剧本内容，包括动作、对白、音效和道具。 |

### 设计原因

每个场次是剧本最重要的编辑单位。作者通常会按场次调整对白、移动剧情、删除重复内容，因此 Schema 把场次拆成 `summary`、`beats` 和 `screenplay` 三层：先看概况，再看节拍，最后修改具体剧本。

## 8. screenplay 剧本内容字段

```yaml
screenplay:
  - type: "action"
    content: "雨水敲打着旧书店二楼的玻璃。林夏关掉最后一盏灯。"
  - type: "dialogue"
    speaker_id: "char_linxia"
    content: "你是谁？"
  - type: "sound"
    content: "门口风铃忽然响了一声。"
  - type: "prop"
    content: "信封上写着：如果你想知道林远山去了哪里，明晚九点，到南桥码头。"
```

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `type` | string | 是 | 内容类型，可选 `action`、`dialogue`、`sound`、`prop`、`narration`。 |
| `speaker_id` | string | 条件必填 | 当 `type` 为 `dialogue` 时必填，对应 `characters.id`。 |
| `content` | string | 是 | 具体内容。 |

### screenplay.type 建议取值

| 取值 | 含义 | 示例 |
| --- | --- | --- |
| `action` | 动作或画面描述 | 林夏走下楼，从门缝边捡起信封。 |
| `dialogue` | 人物对白 | 你是谁？ |
| `sound` | 声音效果 | 门口风铃忽然响了一声。 |
| `prop` | 重要道具或文本信息 | 一封没有署名的牛皮纸信封。 |
| `narration` | 旁白或画外音 | 三年前，一切从这个码头开始。 |

### 设计原因

小说文字通常包含心理描写、环境描写和叙述性语言，但剧本需要更明确地区分“能被看到的动作”“能被听到的对白”“需要呈现的声音或道具”。因此 `screenplay` 使用 `type` 区分内容类型，方便后续转成拍摄剧本、分镜表或配音稿。

## 9. 最小完整示例

```yaml
schema_version: "1.0"
project:
  title: "雨夜来信"
  source_type: "novel"
  target_format: "screenplay"
  genre: ["都市", "悬疑"]
  logline: "林夏收到神秘来信，与周野联手追查三年前失踪案。"
characters:
  - id: "char_linxia"
    name: "林夏"
    role: "protagonist"
    description: "旧书店老板，父亲三年前失踪。"
    goal: "找到父亲失踪的真相。"
locations:
  - id: "loc_bookstore"
    name: "旧书店"
    type: "interior"
    description: "夜晚安静压抑的旧书店。"
script:
  acts:
    - act_id: "act_1"
      title: "神秘来信"
      purpose: "引出主线悬念。"
      scenes:
        - scene_id: "scene_1_1"
          source_chapter: "第一章：雨夜来信"
          location_id: "loc_bookstore"
          time: "夜晚"
          characters: ["char_linxia"]
          summary: "林夏收到一封匿名来信。"
          beats:
            - "林夏准备关店。"
            - "匿名信被塞进门缝。"
          screenplay:
            - type: "action"
              content: "雨水敲打着玻璃，林夏关掉店里的灯。"
            - type: "prop"
              content: "信封上写着：明晚九点，到南桥码头。"
```

## 10. 后续扩展方向

本 Schema 可以继续扩展以下能力：

1. 增加 `version_history`，记录每次 AI 改写和人工修改。
2. 增加 `production_notes`，记录拍摄成本、服化道和场景需求。
3. 增加 `emotion` 字段，标注对白情绪，方便配音或表演指导。
4. 增加 `duration_estimate`，估算每场戏时长。
5. 增加 `validation_rules`，用于自动检查 YAML 是否缺少人物、场景或对白字段。
