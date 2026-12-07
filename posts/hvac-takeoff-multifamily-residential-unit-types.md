---
title: 如何用Quotr.ai加快多户型住宅HVAC算量标记
description: 在多户型住宅 HVAC 算量中，用一条指令让 Quotr.ai Agent 按户型生成图纸标记：
  风管按 LF 量取，管件、风阀、设备、风口按 EA 计数，标记名称保留完整户型编号，
  汇总时各户型仍可独立取数。
slug: hvac-takeoff-multifamily-residential-unit-types
pubDate: 2026-12-07T00:00:00-08:00
authors:
  - quotr-ai
tags:
  - hvac
  - takeoff
  - ai-estimating
  - preconstruction
  - estimating
draft: false
category:
  - software
showOn:
  - industry-insights
bannerImage: ../images/posts/quotr-ai-multifamily-hvac-takeoff-unit-types.png
bannerImageAlt: Quotr.ai 机械图页上的四套户型详图
postBannerImage: ../images/posts/quotr-ai-multifamily-hvac-takeoff-unit-types.png
postBannerImageAlt: Quotr.ai 机械图页上的四套户型详图
---
Authors: [Quotr.ai](../authors/quotr-ai.md)

**简要回答：** 在多户型住宅的HVAC算量中，可利用 Quotr.ai Agent按户型自动生成图纸标记。估算员在指令中指定量取和计数规则、分类图标及命名格式，Agent据此标记风管长度、类型，逐项统计管件、风阀、设备和风口，并将结果归入对应户型。标记生成后，估算员对照原图复核长度、点位和户型归属。在一次实操测试中，该流程让多户型图的标记效率提升了不少。

在一张住宅机械详图中，估算员通常需要沿风管逐段量取长度，再切换到计数工具，分别标记弯头、变径、风阀、设备和风口。每次切换项目类别，都要选用对应的图标并录入名称。如果同一张图纸上排有多个户型详图，还要逐项核对标记的归属。例如，两种户型可能使用相同代号的排风机，汇总时却需要分别取数。随着户型及其变体增多，选点、切换图标、命名和分组会占用越来越多的标记时间。

使用Quotr.ai Agent，可将原本需要逐项完成的量取、计数、图标选择、命名和归组，合并为一次标记任务。估算员只需在指令中定义各类项目的处理规则，例如直管按长度量取、管件和风阀按件计数，并指定各类图标及名称格式。Agent随后在图纸上生成对应的标记，并按户型归组。处理后续户型时，可沿用同一套规则，省去逐个选点、切换图标和录入名称的操作。估算员可以直接从已生成的标记开始复核，重点检查风管是否量全、设备是否落在正确位置，以及数量是否归入对应户型。

## 在指令中明确标记范围

对于多户型住宅机械图，一页图纸上可能存在一套或多套户型图，下达指令时，应明确是处理其中一套详图，还是处理该页上的所有户型。

![Quotr.ai 中同一机械图页上的四套户型详图](../images/posts/quotr-ai-multifamily-hvac-takeoff-unit-types.png)

图 1　Quotr.ai中同一机械图页上的四套户型详图

以图 1 为例，当前机械图页包含 S1.0、S1.0 ALT、S1.1 和 S2.0 四套户型详图。如果本次只需要 S1.0 的工程量，Agent的标记范围就是右上角的S1.0详图。如果需要完成整页算量，则应覆盖这四套详图，并按各自的完整户型名称归组。项目的户型详图分布在多页时，可在指令中指定页码或图号，明确跨页标记的范围。

表 1　多户型住宅 HVAC 算量的三种标记范围对照（单户型、整页与跨页）

| 标记范围 | 本次纳入的详图 |
| --- | --- |
| 单个户型 | 当前页右上角的 S1.0 详图 |
| 当前页所有户型 | 当前页的 S1.0、S1.0 ALT、S1.1 和 S2.0 四套详图 |
| 跨页标记所有户型 | 指定页码或图号内的全部户型详图，每套保留完整户型名称和来源页 |

标记范围决定本轮处理哪些详图，户型名称决定每条工程量归入哪一组。例如，S1.0 和 S1.0 ALT 即使使用相同的排风机代号，也应分别记录。这样，整页或跨页算量完成后，估算员仍能按户型独立汇总，并回到对应详图核对。

### 按类别设置计量方式和命名格式

确定标记范围后，指令还需要说明每类项目怎么计量，以及标记名称要保留哪些信息。在同一套户型详图中，直管沿图示路线量取，以延长英尺（LF）记录；弯头、变径、支管接头、风阀、设备和风口则在各自的位置按件（EA）计数。这样，图上相邻的直管和管件进入估算表时，可以分别按长度和件数汇总。

以排风管的变径为例，若一段 6″ 圆管通过变径接入 4″ 圆管，Agent 应生成两条直管长度标记，并在变径位置生成一条管件计数标记。两条直管各自保留系统和管径，变径则记录两端规格。估算员复核时，可以沿图确认长度线是否在尺寸变化处分段，并单独检查变径是否计入。

标记名称可统一采用「户型｜类别｜规格或图纸代号」。例如，`S1.0 | Equipment | EF-1` 表示 S1.0 户型内的 EF-1 排风机。若 S1.0 ALT 也出现同一设备代号，则使用 `S1.0 ALT | Equipment | EF-1`。两台风机可使用同一类图标，户型前缀让它们在汇总时仍可分别取数。

表 2　HVAC 项目的计量方式与标记命名示例

| 项目类别 | 计量方式 | 标记名称示例 |
| --- | --- | --- |
| 直管 | 沿管路量取，按 LF 记录，保留系统和尺寸 | S1.0 \| Duct \| Exhaust Ø4″ |
| 管件 | 在弯头、变径或支管接头位置按 EA 计数，保留类型和规格 | S1.0 \| Fitting \| Exhaust Reducer Ø6″ to Ø4″ |
| 风阀 | 使用风阀图标按 EA 计数，保留图示类型或代号 | S1.0 ALT \| Damper \| FSD |
| 设备 | 使用设备图标按 EA 计数，保留设备代号 | S1.0 \| Equipment \| EF-1 |
| 风口 | 使用独立的风口图标按 EA 计数，保留风口代号 | S1.0 \| Air Device \| SG-1 |

这套分类、图标和命名规则可以写进同一条 Agent 指令，并在后续户型中复用。生成标记后，估算员可按户型检查单户配置，也可按类别提取不同户型中的同规格项目，为后续工程量汇总和报价提供依据。

### 将标记范围、计量规则和命名要求整合为一条 Agent 指令

在明确标记范围、计量方式及命名格式后，估算员可以将这些要求整合为一条完整的指令，交由 Quotr.ai Agent 执行。对于包含大量重复户型的住宅项目，指令中的计量规则、分类图标和命名格式通常可以跨户型、跨图纸重复使用。随着标记范围扩大，估算员只需调整需要处理的图纸及户型范围，无需为每套户型重新设置标记工具。

以图 1 中的四套户型详图为例，S1.0、S1.0 ALT、S1.1 和 S2.0 包含多个相同类别的 HVAC 项目，但风管走向、管件数量及设备布置存在差异。因此，在指令中既要统一各类项目的标记规则，也要明确要求 Agent 根据每套户型的实际图纸独立量取和计数，并保留完整的户型编号。

以下是一条适用于该页户型详图的 Agent 指令示例。

**Example Prompt**

> Complete the HVAC takeoff for all four unit types shown on the current drawing page, including S1.0, S1.0 ALT, S1.1, and S2.0.
>
> Identify the boundaries of each unit detail and perform the takeoff independently for each unit type. Use the full unit type designation as the prefix for all measurement names.
>
> Measure all ductwork in linear feet using the applicable drawing scale. Separate duct measurements by system, shape, and size. Create separate measurements wherever the duct size or system changes.
>
> Identify and count all duct fittings, including elbows, transitions, and branch connections. Record the applicable system, fitting type, and dimensions.
>
> Count all dampers, HVAC equipment, air devices, and louvers individually. Use the equipment tags, device designations, and dimensions shown on the drawings.
>
> Apply a consistent color and marker symbol to each item category across all unit types. Follow the naming convention and measurement rules defined above.
>
> Keep measurements separated by unit type, even when different units contain identical equipment tags or duct sizes. Treat alternate unit layouts as separate unit types.
>
> Upon completion, summarize the unit types and item categories processed. Identify any remaining unmarked areas, incomplete measurements, or items requiring clarification. Do not assume missing dimensions or specifications.

这条指令涵盖了标记范围、户型识别、风管量取、分类计数、图标设置、命名规则以及任务完成情况说明。估算员还可以根据自身的工作习惯，进一步指定各类别的颜色、图标及名称排列顺序，使生成的标记与现有估算表的分类方式保持一致。

例如，同为 EF-1 的排风机，在 S1.0 和 S1.0 ALT 中可分别命名为 S1.0 EF-1 和 S1.0 ALT EF-1。对于尺寸相同的排风弯头，也可通过户型前缀分别记录。即使多个户型采用相同的设备型号和风管规格，后续仍可独立提取每套户型的工程量。

### 通过补充指令完成剩余标记

对于户型数量较多、图纸内容较复杂的项目，首轮标记可能未覆盖全部指定范围。部分户型可能已经完成风管量取和设备计数，但仍有管件、风阀或风口尚未标记。也可能存在整套户型尚未处理，或部分项目因图纸信息不足而无法确定规格的情况。

此时，估算员可以根据已有标记及任务完成情况，通过补充指令明确剩余工作范围，并要求 Agent 沿用此前设定的计量方式、分类图标和命名格式，在保留已有标记的基础上继续完成算量。

例如，若当前页面的四套户型均已开始标记，但尚未全部完成，可使用以下补充指令。

**Follow-up Prompt**

> Review the existing HVAC takeoff for all four unit types on the current page and continue with any remaining unmarked items.
>
> Compare the existing measurements against each unit detail. Identify and add any missing duct runs, fittings, dampers, equipment, air devices, and louvers.
>
> Preserve all existing valid measurements and avoid duplicate markings. Follow the same naming conventions, colors, marker symbols, and measurement rules used in the previous task.
>
> If any item cannot be identified or measured with confidence, list it separately with its unit type, drawing location, and the information requiring clarification.
>
> Provide a summary of the additional measurements created and any outstanding items requiring manual review.

如果剩余工作范围已经明确，补充指令还可以进一步限定至某一户型或某一项目类别。例如，S1.0 ALT 的风管和设备已经完成标记，仅缺少弯头、变径和风阀，则可以直接要求 Agent 补充对应项目，避免重复处理其他已完成的内容。

表 3　不同标记完成情况下的补充指令示例

| 标记情况 | 补充指令示例 |
| --- | --- |
| 当前页面尚未全部标记完成 | Continue the HVAC takeoff for all remaining unmarked items on the current page. |
| 部分户型尚未处理 | Complete the HVAC takeoff for S1.1 and S2.0 using the previously established measurement and naming rules. |
| 指定户型缺少部分项目 | Complete the missing elbows, transitions, and dampers in S1.0 ALT. Preserve all existing measurements. |
| 多个户型遗漏同一类别 | Review all unit details on the current page and add any missing exhaust louvers. |
| 部分标记名称或图标不统一 | Review and standardize the measurement names and marker symbols according to the previously defined conventions. |
| 部分项目规格无法确认 | List all items with unclear dimensions or designations, including their unit types and drawing locations, for manual review. |
| 需要继续处理后续图纸 | Apply the same HVAC takeoff rules to the remaining specified unit plan sheets. Keep all measurements separated by unit type. |

对于跨页处理的多户型住宅图纸，在每轮任务结束后保留一份简要的完成情况说明，也有助于估算员掌握整体算量进度。说明中可列明已处理的图纸及户型、已完成的项目类别、本轮新增的标记，以及仍需人工确认的内容。尤其是图纸中存在尺寸缺失、设备代号不清或不同详图之间信息不一致的情况，单独列出待确认事项，可以为后续复核提供明确依据。

通过这种连续补充的方式，估算员可以将同一套算量规则应用于整个住宅项目。即使标记工作需要分多轮完成，也无需反复定义分类、图标和命名格式。随着户型数量和图纸页数增加，统一规则所节省的重复操作时间也会更加明显，估算员的工作重点可以逐步转向工程量复核和图纸疑问的处理。

## 复核 AI 生成的标记与各户型工程量

Quotr.ai Agent 完成标记后，估算员可以直接在图纸上查看各类风管的量取路径、管件及设备的标记位置，并结合 Measurement 列表检查各户型的工程量。由于标记过程中已经统一了分类图标和命名格式，估算员可以根据不同颜色及图标快速区分项目类别，并通过名称中的户型编号核对工程量归属。

以图 2 为例，S1.0、S1.0 ALT、S1.1 和 S2.0 的 HVAC 标记显示在同一张图纸上。右侧 Measurement 列表分别记录了各类项目的名称及数量。例如，S1.0 和 S1.0 ALT 均包含 EF-1 排风机及 14″×8″ 排风百叶，但由于标记名称中保留了各自的户型编号，这些项目可以分别统计。同样，规格相同的排风弯头在不同户型中也可能具有不同的数量，估算员可以直接对照相应的户型详图进行复核。

图 2　Quotr.ai Agent 生成的多户型 HVAC 图纸标记及分类工程量

对于住宅 HVAC 算量，复核工作主要涉及测量准确性、项目完整性及户型归属三个方面。风管需要核对图纸比例、系统类型、截面尺寸和实际量取路径，尤其应关注尺寸变化及支管连接位置。管件、风阀、设备和风口则需要检查是否存在漏标、重复计数或类型识别错误。对于布置相近的户型及其变体，还需要确认各项标记是否归入正确的户型。

表 4　AI 生成的 HVAC 标记复核要点

| 复核项目 | 主要复核内容 |
| --- | --- |
| 风管（Ductwork） | 图纸比例、系统类型、截面形状、尺寸、量取路径及长度 |
| 管件（Fittings） | 弯头、变径及支管接头的类型、规格、位置和数量 |
| 风阀（Dampers） | 风阀类型、尺寸、安装位置及数量 |
| 设备（Equipment） | 设备代号、设备类型、标记位置及数量 |
| 风口及百叶（Air Devices & Louvers） | 风口代号、百叶尺寸、系统类别及数量 |
| 户型归属（Unit Type） | 户型编号是否准确，标准户型与变体户型是否分别统计 |
| 标记一致性（Measurement Consistency） | 同类项目的计量单位、命名格式、颜色及图标是否统一 |

在多户型住宅项目中，户型归属的准确性尤为重要。户型详图通常反映的是单套住宅的工程量，后续估算还需要根据各户型在建筑中的实际套数进行汇总。如果某项工程量被错误地归入另一户型，即使当前图页的合计数量正确，在乘以对应户型套数后，仍可能产生较大的工程量偏差。

完成复核后，估算员只需对存在问题的标记进行调整，即可获得按户型和项目类别整理的单户工程量。对于本次多户型住宅算量，Quotr.ai Agent 承担了大部分图纸量取、逐项计数、图标切换及名称录入工作，人工操作主要集中在结果复核和必要修正上。这一工作方式显著减少了重复标记和后续整理所需的时间，也为按户型汇总整个项目的工程量提供了基础。

## 从单户工程量到整个项目的工程量

在多户型住宅项目中，一套户型详图通常对应建筑中多套具有相同或相似布置的住宅。因此，完成各户型的 HVAC 标记后，还需要结合楼层平面图及户型分布表，确定每种户型的实际套数，将单户工程量换算为整个项目的工程量。

这也是在 AI 标记阶段保留完整户型编号的重要原因。即使不同户型采用相同型号的设备、相同规格的风管和管件，其单户工程量及实际套数仍可能存在差异。通过在标记名称中加入户型编号，估算员可以直接提取各户型的工程量，并与相应的住宅套数进行匹配，无需在标记完成后重新拆分和整理数据。

以 S1.0、S1.0 ALT、S1.1 和 S2.0 四种户型为例，假设各户型的实际套数及单户工程量如下。

表 5　不同户型的单户 HVAC 工程量及住宅套数（示例数据）

| 户型 | 住宅套数 | Ø4″ 排风管（LF/户） | Ø4″ 排风弯头（个/户） | EF-1（台/户） | 14″×8″ 排风百叶（个/户） |
| --- | --- | --- | --- | --- | --- |
| S1.0 | 20 | 24 | 2 | 1 | 1 |
| S1.0 ALT | 8 | 18 | 2 | 1 | 1 |
| S1.1 | 15 | 28 | 3 | 1 | 1 |
| S2.0 | 12 | 22 | 2 | 1 | 1 |
| 合计 | 55 | — | — | — | — |

各项工程量可按照以下方式汇总。

项目工程量 = Σ（各户型单户工程量 × 对应户型套数）

例如，Ø4″ 排风管的总长度为：

24 × 20 + 18 × 8 + 28 × 15 + 22 × 12 = 1,308 LF

按照相同的计算方式，可以得到各户型对应的管件、设备及风口总量。

表 6　按住宅套数汇总后的 HVAC 工程量（示例数据）

| 户型 | Ø4″ 排风管（LF） | Ø4″ 排风弯头（个） | EF-1（台） | 14″×8″ 排风百叶（个） |
| --- | --- | --- | --- | --- |
| S1.0 | 480 | 40 | 20 | 20 |
| S1.0 ALT | 144 | 16 | 8 | 8 |
| S1.1 | 420 | 45 | 15 | 15 |
| S2.0 | 264 | 24 | 12 | 12 |
| 合计 | 1,308 | 125 | 55 | 55 |

对于实际项目，还应结合楼层平面图及设计说明，核对标准户型、变体户型和特殊楼层之间的差异。公共区域风管、共用立管、屋面设备及其他未包含在单户详图中的项目，应根据相应图纸单独统计，避免重复计算或遗漏。

按户型组织标记的另一个优势体现在设计变更阶段。当某一户型的风管布置、设备配置或住宅套数发生调整时，估算员可以定位至对应户型，更新受影响的标记或套数，并重新汇总相关工程量。其他未发生变化的户型仍可沿用原有数据。

随着住宅项目规模扩大，这种按户型建立和维护工程量的方式能够进一步减少重复算量工作。Quotr.ai Agent 在图纸标记阶段完成的分类、命名和户型区分，可以直接服务于后续的工程量汇总、成本估算及设计变更管理。

## 从 HVAC 到电气，AI 自动标记同样适用于其他重复户型算量

多户型住宅项目中的重复算量工作同样存在于电气、给排水等专业。尽管不同专业的计量对象、图纸符号及分类方式有所区别，但按照户型识别图纸内容、分类生成标记、统一命名并汇总工程量的基本逻辑是一致的。

以住宅电气算量为例，一套户型详图中通常包含多种灯具、照明控制装置、插座及其他电气设备。即使不同户型采用相同的灯具型号和插座规格，其数量及布置也可能存在差异。尤其是在包含大量户型及其变体的住宅项目中，估算员需要反复识别图例、切换标记图标、录入设备型号，并区分各项工程量所属的户型。

使用 Quotr.ai Agent 时，估算员同样可以根据电气图例和自身的估算习惯，在指令中定义各类电气项目的识别、计数及命名规则。例如，将灯具按照型号分类，将照明控制装置按照开关及传感器类型分类，将插座按照功能及规格分类，并在所有标记名称前保留户型编号。Agent 随后可按照统一规则处理指定范围内的户型详图。

表 7　不同专业在多户型住宅中的 AI 标记应用示例

| 专业 | 标记类别 | 标记内容 | 命名示例 |
| --- | --- | --- | --- |
| HVAC | Ductwork | 按系统、形状及尺寸量取风管长度 | S1.0 EA Duct Ø4″ |
| HVAC | Fittings | 按类型及规格统计管件数量 | S1.0 EA Elbow Ø4″ |
| HVAC | Equipment | 按设备代号统计数量 | S1.0 EF-1 |
| Electrical | Lighting | 按灯具型号统计数量 | S1.0 Light A |
| Electrical | Lighting Control | 按控制装置类型统计数量 | S1.0 Occupancy Sensor |
| Electrical | Power | 按插座类型及规格统计数量 | S1.0 GFCI Receptacle |
| Plumbing | Piping | 按管道系统及管径量取长度 | S1.0 CW Pipe ½″ |
| Plumbing | Plumbing Fixtures | 按卫生器具类型及型号统计数量 | S1.0 Water Closet WC-1 |

这种标记方式也适用于酒店客房、学生公寓及其他具有重复单元布局的建筑项目。只要图纸能够明确区分不同的单元类型，估算员就可以根据相应专业的算量要求制定标记规则，并将其应用于多套单元详图。对于布局相近但局部配置不同的单元，则可以保留独立编号，分别统计工程量。

## AI 如何改变多户型住宅的算量工作

在传统的多户型住宅算量过程中，估算员需要将大量时间投入到图纸标记本身。即使已经明确风管规格、设备型号和计量方式，仍需逐段量取、逐个选点、切换图标、录入名称，并在完成标记后整理不同户型的工程量。随着户型数量增加，这些重复操作所占用的时间也会随之增加。

Quotr.ai Agent 允许估算员将已有的算量经验和命名习惯写入指令，并在多个户型之间重复应用。对于采用相同计量标准的图纸，估算员无需为每套户型重新建立标记类别，也无需逐一修改标记名称。Agent 可以根据指令完成图纸识别、分类标记和户型区分，估算员则可以将更多时间用于检查图纸信息、核实工程量及处理特殊设计条件。

在本次多户型住宅 HVAC 算量的实际应用中，使用 Quotr.ai Agent 后，大部分常规标记工作均可通过指令完成，估算员主要负责检查生成结果、补充遗漏项目及修正识别偏差。与逐项手动标记相比，整个户型详图的处理效率有了明显提升。

对于重复程度较高的住宅项目，AI 自动标记的优势会随着户型数量、图纸数量及标记类别的增加而进一步体现。一套清晰的算量规则可以持续应用于后续图纸，使估算员减少重复操作，同时保持不同户型之间计量方式、分类标准及命名格式的一致性，为后续工程量汇总和成本估算提供更清晰的数据基础。