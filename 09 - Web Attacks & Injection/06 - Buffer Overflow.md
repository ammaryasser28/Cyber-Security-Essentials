| Topic | Level | Reading Time | Prerequisites |
|---|---|---|---|
| Buffer Overflow | Intermediate | ~30 min | Input Attacks Fundamentals |

> **الهدف من الـ Section ده:**  
> هتفهم إيه اللي بيحصل لما برنامج يكتب داتا أكتر من المساحة اللي حجزها في الذاكرة، وإزاي الـ stack frame بيتكوّن وليه الـ return pointer هو الهدف، وإيه أنواع الـ buffer overflow ونتايجها، وإيه الدفاعات (من اللغات الآمنة لحد stack canaries وASLR) وإيه اللي الـ SOC يلاحظه.


## Learning Objectives

By the end of this section, you will be able to:

- Define a **buffer overflow** and explain how unchecked copying lets surplus data overwrite adjacent memory.
- Name the **unsafe C/C++ functions** that commonly cause it.
- Describe a **stack frame** and why an overflow reaches the **saved frame pointer** and **return pointer**.
- Follow the four-step overflow example and explain why a crash can become code execution.
- Explain how a **NOP sled** and a hijacked **return address** redirect the **instruction pointer** to the attacker's shellcode, and why the program can continue without crashing.
- List the types of overflow and their consequences, including **Heartbleed** as an over-read.
- Explain the defences: bounded functions, memory-safe languages, **stack canaries**, **DEP/NX**, and **ASLR**.
- List the SOC signals that suggest overflow attempts.

## Table of Contents

- [Learning Objectives](#learning-objectives)
- [What Is a Buffer Overflow](#what-is-a-buffer-overflow)
  - [Definition](#definition)
  - [Why It Is an Input Problem](#why-it-is-an-input-problem)
  - [Typical Cause](#typical-cause)
  - [Why C and C++ Are Especially Vulnerable](#why-c-and-c-are-especially-vulnerable)
- [The Stack: Where the Danger Lives](#the-stack-where-the-danger-lives)
  - [A Stack Frame](#a-stack-frame)
  - [Vulnerable Code](#vulnerable-code)
- [The Overflow, Step by Step](#the-overflow-step-by-step)
- [From Crash to Code Execution: Hijacking the Return Address](#from-crash-to-code-execution-hijacking-the-return-address)
  - [A Simpler Model: The Memory Street](#a-simpler-model-the-memory-street)
  - [Normal Execution Flow](#normal-execution-flow)
  - [The Attacker's Payload: NOP Sled and Shellcode](#the-attackers-payload-nop-sled-and-shellcode)
  - [Overwriting the Return Pointer](#overwriting-the-return-pointer)
  - [Why Bother Overwriting the Return Address](#why-bother-overwriting-the-return-address)
  - [Why This Is So Dangerous: The Trust Problem](#why-this-is-so-dangerous-the-trust-problem)
  - [Attack Flow](#attack-flow)
- [Types and Consequences](#types-and-consequences)
  - [Types](#types)
  - [Consequences](#consequences)
- [Defending Against Buffer Overflows](#defending-against-buffer-overflows)
  - [Prevention](#prevention)
  - [SOC Detection](#soc-detection)
- [Career Path Connections](#career-path-connections)
- [Key Terms Glossary](#key-terms-glossary)
- [Summary](#summary)

## What Is a Buffer Overflow

### Definition

الـ **buffer overflow** هي ثغرة بتحصل لما برنامج **يكتب داتا في memory buffer أكتر من اللي يتسع**، فالداتا الزيادة **بتكتب فوق الذاكرة المجاورة.**

### Why It Is an Input Problem

الـ validation الضعيف **مش بس بيسمح للمهاجم ينفذ أوامر**، ده كمان **ممكن يعمل crash للنظام أو denial of service.** string مكتوبة في حقل "age" ممكن **تعمل crash لتطبيق مابيعملش validate.**

لما buffer بيتحجز، البرنامج بيقول للنظام محتاج كام byte، والـ buffer بيتعمل **بالحجم ده بالظبط.** لو الداتا اتنسخت من غير فحص الحجم، **الزيادة بتتسرب للذاكرة المجاورة**: متغيرات تانية، وsaved registers، وـ **return address.**

تشبيه: كوباية بتسع 200 مل، وإنت بتصب فيها لتر من غير ما تبص. الزيادة مابتختفيش، بتنزل على الترابيزة وعلى الورق اللي جنبها.

### Typical Cause

دوال C/C++ غير آمنة زي **`strcpy` و`gets` و`sprintf`**، **بتنسخ من غير ما تفحص الطول.**

```mermaid
flowchart LR
    A["Buffer allocated at an exact size, e.g. 16 bytes"] --> B["Data copied in without a length check"]
    B --> C["Surplus spills into neighboring memory"]
    C --> D["Other variables, saved registers, return address overwritten"]
```

### Why C and C++ Are Especially Vulnerable

لغتي **C** و **C++** زي إنك تدّي لحد مفاتيح مخزن (**warehouse**) بدون أي حارس أمن. المفروض إنك موثوق فيك تاخد بس اللي محتاجه، ومحدش بيتأكد إنك ماعديتش الحد المسموح.

اللغتين دول **مبيعملوش bounds checking تلقائي** لما تكتب بيانات جوه buffer، يعني مفيش فحص تلقائي بيتأكد إن البيانات المكتوبة مش هتتعدى حدود الـ buffer.

قارن كده بلغات زي **Python** أو **Java**، اللي بتتصرف كأنها مدير مخزن صارم: لو حاولت تحط عدد أصناف أكتر من اللي الرف بيستحمله، المدير بيوقفك فورًا برسالة خطأ.

مثال عملي:

```c
char buffer[10];  // البافر ده يقدر يستحمل 10 بايتات بأمان
```

لو الكود بتاعك حاول يكتب 50 بايت جواه، لغات C وC++ مش هتوقفك أو تحذرك. البرنامج ببساطة هيسيب الـ 40 بايت الزيادة تكتب فوق أي حاجة موجودة في الذاكرة اللي بعده.

> [!NOTE]
> ده trade-off واضح: لغات C وC++ بتدّي المبرمج تحكم مباشر في الذاكرة، وده ممتاز للسرعة والأداء (زي في أنظمة التشغيل)، لكن القوة دي جاية مع مسؤولية إن المبرمج نفسه يتأكد يدويًا إن المدخلات (inputs) أبدًا ما بتتعداش حدود الـ buffer.

## The Stack: Where the Danger Lives

### A Stack Frame

| Element | Role |
|---|---|
| `buff[16]` | الـ buffer ذو الـ 16 byte |
| **SFP** | Saved frame pointer |
| **Return pointer** | **المكان اللي التنفيذ هيكمّل منه** |
| `main()`'s stack frame | الـ frame بتاع الدالة المستدعية |

الداتا المكتوبة في الـ buffer **بتتملي ناحية العناوين الأعلى**، فالـ overflow بيجري في **الـ SFP وبعدين الـ return pointer.**

### Vulnerable Code

```c
int overflow(char* input1) {
    char buff[16];
    strcpy(buff, input1);
    return 0;
}

int main(int argc, char* argv[]) {
    overflow(argv[1]);
}
```

الـ `strcpy` **بينسخ لحد نهاية الـ input**، من غير أي فحص للطول مقابل الـ buffer ذو الـ 16 byte.

```mermaid
flowchart TD
    A["Lower addresses"] --> B["buff 16 bytes: filled first"]
    B --> C["SFP: saved frame pointer"]
    C --> D["Return pointer: where execution resumes"]
    D --> E["main stack frame"]
    F["Writing past the buffer moves upward: buffer, then SFP, then return pointer"] -.-> B
```

> [!NOTE]
> The stack frame order matters because of direction: the buffer sits below the saved frame pointer and the return pointer, and writes move upward. An overflow therefore does not randomly corrupt memory, it walks straight into the two values that control where the function returns.

## The Overflow, Step by Step

| # | Input | What Happens |
|---|---|---|
| 1 | **Normal input** | string قصيرة بتتسع في الـ 16 byte، والبرنامج شغال |
| 2 | **Input بيملا الـ buffer** | الـ 16 byte كلها مستخدمة ومفيش حاجة وراها اتكتب فوقها |
| 3 | **Oversized input** (32 × `A`) | `strcpy` بيكمّل نسخ بعد الـ 16 byte: الـ A's الزيادة **بتكتب فوق الـ SFP وبعدين الـ return pointer** |
| 4 | **الدالة بترجع** | الـ return pointer دلوقتي فيه `0x41414141` (ASCII لـ "AAAA")، فالـ CPU **بيقفز لعنوان غير صالح**: **segmentation fault** |

**ليه ده مهم:** لو المهاجم **زوّد عنوان بيتحكم فيه** بدل داتا عشوائية، **الـ crash بيتحول لـ code execution.**

```mermaid
flowchart LR
    A["32 A characters copied into a 16-byte buffer"] --> B["Overwrites SFP then return pointer with 0x41414141"]
    B --> C["Function returns to an invalid address"]
    C --> D["Segmentation fault: crash"]
    E["If the attacker controls the address instead of random data"] --> F["Crash becomes code execution"]
```

> [!WARNING]
> The lecture's small numeric example is illustrative. In practice the input must exceed the buffer plus the saved frame pointer to reach the return pointer, and the exact distance depends on the architecture and compiler. The point to remember is the principle: oversized input can reach the return pointer, and control of that value is control of execution.

## From Crash to Code Execution: Hijacking the Return Address

الـ Step by step اللي فوق انتهى بـ crash لأن الـ return pointer اتكتب فوقه بـ `AAAA`. الجزء ده بيشرح إزاي المهاجم بيحوّل نفس الـ overflow ده لتنفيذ كود، بنفس طريقة الـ Exploit الحقيقي.

### A Simpler Model: The Memory Street

تخيل ذاكرة البرنامج زي شارع طويل مليان بيوت، كل بيت (memory address) عنده عنوان مميز: A, B, C, D, E... (في الأنظمة الحقيقية دي بتكون عناوين hex طويلة زي `0x7ffee23a`، لكن هنبسّطها لحروف).

كل بيت (عنوان ذاكرة) بيخزّن واحد من الاتنين دول:

- تعليمة برنامج (**instruction**) هتتنفذ.
- بيانات (**data**)، زي حاجة المستخدم كتبها.

كل مرة البرنامج بيستقبل إدخال (**input**) من المستخدم، زي اسم، كلمة مرور، أو ملف، البيانات دي بتتحط في واحد من عناوين الذاكرة دول كمان.

> [!IMPORTANT]
> ده بالظبط السبب اللي بيخلي التعامل مع الإدخال (**input handling**) أمر حرج جدًا: بيانات المستخدم وتعليمات البرنامج عايشين في نفس "الحي" (فضاء الذاكرة). لو معندكش تحكم في اللي المستخدم بيحطه، هو ممكن نظريًا يتدخل في التعليمات اللي جنبه.

### Normal Execution Flow

نتخيل الجانب الشمال من "شارع الذاكرة" بتاعنا: التعليمات بتشتغل بالترتيب، الأول في عنوان A، بعدين B.

- عند عنوان **C**، البرنامج بيقول: "أنا محتاج أروح أعالج الـ buffer الموجود في عنوان **Q**، ده المكان اللي هعالج فيه إدخال المستخدم."
- البرنامج بيقفز لـ Q، ويعالج البيانات هناك (مثلًا: يتحقق من كلمة مرور، أو يقرأ اسم ملف).
- لما يخلص، هو بيدوّر على **return pointer**، وهي ملاحظة متسيبة (**note left behind**) بتقول: "لما تخلص هنا، ارجع لعنوان D."
- البرنامج بيتبع الـ pointer ده، بيرجع لـ D، ويكمّل شغله بشكل طبيعي.

> [!TIP]
> فكّر في الموضوع ده زي مدير بيسيب مكتبه (C) عشان يشيك على حاجة بسرعة في غرفة الملفات (Q)، وعنده ورقة صغيرة (sticky note) مكتوب فيها "ارجع لمكتبك (D) لما تخلص." طالما الورقة دي مالهاش أي تلاعب، كل حاجة هتمشي بسلاسة.

### The Attacker's Payload: NOP Sled and Shellcode

دلوقتي نبص على الجانب اليمين، النسخة المُستغَلّة (**exploited**) من نفس البرنامج.

عنوان **Q** هو نفسه المكان اللي البرنامج بيخزّن ويعالج فيه إدخال المستخدم، بالظبط زي قبل كده. لكن المرة دي، المستخدم فعليًا مهاجم (**attacker**)، وبدل ما يكتب اسم أو كلمة مرور عادية، هو عن قصد بيبعت بيانات أكتر بكتير من اللي Q اتصمم يستحملها.

فيضان البيانات الزيادة ده مش بيختفي، هو بيفيض على الذاكرة المجاورة لـ Q مباشرة، بنفس الطريقة اللي مثال الـ 15 عربية فاض بيها من موقف عنده 10 أماكن بس.

كتير من بيانات الفيضان ده بتتملى بحاجة اسمها **NOP (No Operation)**، وهي تعليمة خاصة معناها حرفيًا "متعملش حاجة، بس انتقل للتعليمة اللي بعدها".

> [!NOTE]
> فكّر في الـ NOPs كـ "حشو" (**padding**)، زي الفقاعات البلاستيكية (bubble wrap) اللي المهاجم بيستخدمها عشان يملى المساحة بأمان لحد ما يوصل بالظبط للنقطة اللي عايز يضربها.

### Overwriting the Return Pointer

فتكر الـ sticky note من قبل كده؟ الـ **return pointer** اللي بيقول للبرنامج "ارجع لعنوان D لما تخلص"؟

فيضان الـ NOP padding بيكون كبير بما فيه الكفاية إنه **يكتب فوق الملاحظة دي بالكامل (overwrites)**. المهاجم بيستبدلها بعنوان من عنده هو، عنوان بيشاور على كود ضار (**malicious code**) هو خبّاه سرًا في الذاكرة، غالبًا جوه نفس الإدخال الفائض ده.

في آخر الكود الضار بتاعه، المهاجم بيضيف تعليمة أخيرة: "ارجع لعنوان D الأصلي."

ليه المهاجم يتعب نفسه ويرجع لـ D؟ عشان البرنامج يبان كإنه خلص شغله بشكل طبيعي تمامًا، من غير أي انهيار (**crash**)، من غير أي رسالة خطأ، مفيش أي حاجة تلفت نظر المستخدم أو النظام.

**النتيجة**: الكود الضار بيتنفذ بالكامل، وبعدين البرنامج بيكمّل شغله كإن مفيش حاجة حصلت.

### Why Bother Overwriting the Return Address

سؤال مهم لازم نطرحه: لو المهاجم أصلًا قدر يحط كود ضار (**shellcode**) جوه الذاكرة، ليه هو محتاج الخطوة الإضافية دي بتاعة اختطاف الـ return address؟

**الإجابة**: لأن **memory ≠ execution** (وجود الكود في الذاكرة مش نفس تنفيذه).

الـ CPU مبيمسحش الذاكرة كلها بادوّر على كود يشغّله. هو بينفذ بس التعليمة الموجودة في العنوان اللي بيشاور عليه سجل خاص اسمه **instruction pointer** (بيتسمى IP، EIP، أو RIP على حسب النظام).

> [!TIP]
> فكّر في الذاكرة زي رف كتب ضخم مليان صفحات. مجرد إن صفحة فيها تعليمات خطيرة موجودة على الرف مش معناه إن حد بيقراها. لازم حد يفتح الكتاب فعليًا على الصفحة دي بالظبط عشان الكلام اللي فيها يكون له تأثير. الـ instruction pointer زي علامة الكتاب (**bookmark**) اللي بتقول للـ CPU بالظبط أي صفحة (عنوان) يقرأ بعد كده.

يعني حتى لو الـ shellcode الضار موجود بهدوء في الـ RAM، هو مجرد بيانات خاملة (**inert data**)، غير ضارة تمامًا، لحد ما علامة الكتاب بتاعة الـ CPU (الـ instruction pointer) يتم توجيهها ليه.

وده بالظبط الغرض الكامل من اختطاف الـ return address: هي طريقة المهاجم إنه يجبر الـ CPU على تحريك علامة الكتاب بتاعته لتشاور على الكود الضار بتاعه، وبكده يجبر المعالج (**processor**) أخيرًا يقرأ الصفحة دي وينفذها.

### Why This Is So Dangerous: The Trust Problem

تخيل برنامج موثوق ومعروف جدًا، زي حاجة صادرة من Microsoft مثلًا، فيه الثغرة دي.

لما الـ exploit يشتغل، نظام التشغيل مبيشوفش "برنامج مهاجم" شغال، هو بيشوف البرنامج الشرعي، الموقّع (**signed**)، والموثوق فيه، بيعمل شغله العادي.

حتى محلل أمان بيراقب النظام ممكن يشوف الموضوع ويقول: "ده بس برنامج Microsoft شغال، مفيش حاجة تقلق."

> [!IMPORTANT]
> ده بالظبط اللي بيخلي هجمات الـ Buffer Overflow خطيرة جدًا، هي بتختبي جوه برامج موثوقة وبتستغل الثقة اللي البرنامج ده أصلًا عنده. ده كمان السبب اللي بيخلي تحديثات البرامج والـ patches مهمة جدًا: كل مرة تشوف "critical security update" في patch note، فيه احتمال كبير إن ده بيصلّح bug زي ده بالظبط، وبيقفل باب كان المهاجمين ممكن يعدوا منه متنكرين كضيف موثوق.

### Attack Flow

المخطط التالي بيوضح تسلسل هجوم الـ Buffer Overflow، من الإدخال الفائض وحتى تنفيذ الكود الضار والعودة للتنفيذ الطبيعي:

```mermaid
flowchart LR
    A["Attacker Sends Oversized Input<br/>Exceeds Buffer Q Capacity"] --> B["Data Overflows<br/>Into Neighboring Memory"]
    B --> C["NOP Padding Fills Space<br/>Until Reaching Target Location"]
    C --> D["Return Address<br/>Overwritten"]
    D --> E["CPU Instruction Pointer<br/>Redirected to Malicious Code"]
    E --> F["Malicious Code Executes"]
    F --> G["Jump Back to Original<br/>Return Address D"]
    G --> H["Program Continues Normally<br/>No Visible Crash or Error"]
```

والمخطط التالي بيوضح الفرق بين مسار التنفيذ الطبيعي ومسار التنفيذ بعد الاستغلال:

```mermaid
flowchart TB
    subgraph Normal["Normal Execution Path"]
        direction LR
        A1["Address C"] --> A2["Jump to Buffer Q<br/>Process Input"] --> A3["Follow Return Pointer"] --> A4["Return to Address D"]
    end
    subgraph Exploited["Exploited Execution Path"]
        direction LR
        B1["Address C"] --> B2["Jump to Buffer Q<br/>Oversized Input Received"] --> B3["Return Pointer Overwritten"] --> B4["Execute Malicious Code"] --> B5["Jump Back to Address D"]
    end
```

## Types and Consequences

### Types

| Type | Description |
|---|---|
| **Stack-based** | بيكتب فوق الـ stack (return address، saved registers). **النوع الكلاسيكي** المشروح في المحاضرة |
| **Heap-based** | بيكتب فوق الذاكرة المحجوزة ديناميكياً (`malloc`, `new`)، زي objects مجاورة أو heap metadata |
| **Integer overflow** | حساب الحجم **بيلف (wraps around)**، فبيتحجز buffer أصغر من اللازم وبعدين بيتملي زيادة |
| **Off-by-one error** | كتابة **byte واحد بس** بعد نهاية الـ buffer |
| **Format string flaws** (ذات صلة) | مدخل المستخدم بيتستخدم كـ `printf` format string، وده بيسمح بقراءة أو كتابة الذاكرة |

### Consequences

| Consequence | Example |
|---|---|
| **Crash أو denial of service** | البرنامج بيقع |
| **Corrupted data أو logic** | قلب متغير زي `isAdmin` |
| **Arbitrary code execution وprivilege escalation** | shellcode، return-to-libc، ROP |
| **Information disclosure** | تسريب من الذاكرة، زي **Heartbleed** (over-read) |

```mermaid
flowchart TD
    A["Buffer overflow"] --> B["Crash or denial of service"]
    A --> C["Corrupted data or logic: flip isAdmin"]
    A --> D["Code execution and privilege escalation"]
    A --> E["Information disclosure via memory leaks: Heartbleed"]
```

> [!IMPORTANT]
> Heartbleed shows that the same bug family does not only write: an over-read returns more memory than it should, leaking secrets without any code being run. Both directions are "the program trusted a length it never checked".

## Defending Against Buffer Overflows

### Prevention

| Defence | How It Helps |
|---|---|
| **Secure coding** | فحص طول المدخل. استخدم دوال بتحدد الطول (`fgets`, `snprintf`, `strncpy` بحذر) و**ماتستخدمش `gets` ولا `strcpy` من غير فحص** |
| **Memory-safe languages** | **Rust وGo وJava وPython وC#** بتفحص الحدود أوتوماتيك |
| **Stack canaries** | قيمة عشوائية قبل الـ return address؛ **لو اتغيرت، البرنامج بيوقف نفسه** |
| **DEP / NX bit** | بيعلّم الـ stack والـ heap كذاكرة **غير قابلة للتنفيذ** |
| **ASLR** | بيعشّوي تخطيط الذاكرة فالعناوين **صعب تتوقع** |
| **Testing and patching** | fuzzing، وstatic analysis (SAST)، وAddressSanitizer، وتحديث الـ libraries |

```mermaid
flowchart LR
    A["Overflow attempt"] --> B{"Canary value changed?"}
    B -->|"Yes"| C["Program aborts before the corrupted return"]
    B -->|"No"| D{"Memory executable?"}
    D -->|"No: DEP/NX"| E["Injected code cannot run"]
    D -->|"Yes"| F{"Addresses predictable?"}
    F -->|"No: ASLR"| G["Attacker cannot reliably aim"]
```

> [!TIP]
> Each defence breaks a different step of an exploit: canaries catch the overwrite, DEP/NX stops injected code from running, and ASLR makes the target address unpredictable. This is defense in depth inside a single process, and it is why a bare overflow rarely gives an attacker code execution on a modern, well-built system.

### SOC Detection

| Signal | What It Suggests |
|---|---|
| **Service crashes متكررة** وسجلات **segmentation fault** | محاولات overflow فاشلة |
| **EDR alerts** على child processes غير طبيعية | استغلال ناجح |
| **سلاسل طويلة من حروف مكررة** (`AAAA…`) أو **NOP sleds** في الـ requests | payload بيحاول يوصل للـ return pointer |

> [!NOTE]
> Unlike the injection attacks in this category, a buffer overflow is not specific to web applications: it affects any program written in an unsafe language, including network services, drivers, and desktop software. The web is only one place the oversized input can arrive from, so it sits next to the injection attacks in this module because the root cause is the same: input trusted without checking it.

## Career Path Connections

| Career Path | How This Topic Applies |
|---|---|
| SOC Analyst | Correlates repeated service crashes and EDR child-process alerts with suspicious oversized requests |
| Penetration Tester | Uses fuzzing to find crashes in services, then analyzes whether control of the return pointer is achievable |
| GRC | Memory-safety and secure-coding requirements appear in software assurance and vendor risk assessments |
| Cloud Security | Native-code components, containers, and agents carry the same risk, and patching base images is the defence |

## Key Terms Glossary

| Term | Definition |
|---|---|
| Buffer Overflow | Writing more data into a memory buffer than it can hold, overwriting adjacent memory |
| Stack Frame | The memory region holding a function's local variables, saved registers, and return address |
| SFP | Saved Frame Pointer, stored in the stack frame |
| Return Pointer | The saved address where execution resumes after a function returns |
| Segmentation Fault | A crash caused by accessing invalid memory |
| Stack Canary | A random value placed before the return address and checked before returning |
| DEP / NX | Data Execution Prevention, marking memory regions as non-executable |
| ASLR | Address Space Layout Randomization, randomizing memory layout |
| NOP Sled | A long run of no-operation instructions used to make a jump target easier to hit |
| Over-Read | Reading beyond a buffer's bounds, leaking memory contents |
| Heartbleed | A well-known over-read vulnerability that leaked memory from affected servers |

## Summary

- **A buffer overflow writes more data than a buffer holds:** والزيادة بتكتب فوق الذاكرة المجاورة.
- **Unsafe C/C++ functions are the typical cause:** `strcpy` و`gets` و`sprintf` من غير فحص طول.
- **The stack layout makes the return pointer reachable:** buffer ثم SFP ثم return pointer، والكتابة بتتحرك لفوق.
- **A crash can become code execution:** لو المهاجم تحكم في العنوان اللي بيتكتب في الـ return pointer.
- **Memory ≠ execution:** الـ shellcode في الذاكرة مجرد داتا لحد ما الـ instruction pointer يشاور عليه، وده بالظبط اللي الـ return address المخطوف بيعمله.
- **Five related types exist:** stack-based وheap-based وinteger overflow وoff-by-one وformat string.
- **Consequences range from a crash to code execution and data leaks:** Heartbleed مثال على الـ over-read.
- **Defences stack up:** دوال محددة الطول، لغات آمنة، canaries، DEP/NX، ASLR، وtesting.
- **SOC signals are crashes, EDR child-process alerts, and repeated-character or NOP-sled payloads.**

