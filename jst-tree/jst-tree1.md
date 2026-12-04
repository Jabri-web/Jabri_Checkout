18:xx – الجمعة – 4 ديسمبر 2026

وصلنا الآن إلى Code131، ولذلك يتغير سجل آخر كود موثق في شجرة OE من Code130 إلى Code131. لكن يلزم التفريق بين وصول نسخة إنتاجية جديدة وبين إغلاق البرهان الرياضي.

قراءتي للوثيقة: فيها مساران متجاوران، ويجب إبقاؤهما منفصلين:

* JST: تعريفات ومقترحات بنيوية عامة، مستلهمة من أمثلة OE، لكنها لا تصبح قوانين عامة بمجرد صياغتها.

* OE / Code131: تدقيق برمجي لعلاقة الأحواض ، مع إعادة اختبار الهوية العددية والنسبة.

والقاعدة التي وضعتها الوثيقة نفسها صحيحة منهجياً: الكود يتحقق من البرهان، ولا يحل محله.

### 1\. تدقيق Code131

الكود يحافظ على منطق Code130، ويضيف إليه تحسينات هندسية جيدة:

* يبني الشجرة مرة واحدة حتى أكبر عمق مطلوب.

* يفصل بناء الشجرة عن تدقيق كل عمق.

* يتحقق من علاقة الأب عبر `T(child) == y`.

* يستبدل `print` بالتسجيل `logging`.

* يعيد نتيجة منظمة عبر `BasinResult`.

* يتحقق من علاقات الاحتواء والانفصال وهوية الفرق بين الأحواض.

لكن توجد نقطة مهمة في سجل التحقق: أرسلتَ مصدر Code131، ولم ترسل سجل تشغيله الفعلي. لذلك لا أستطيع أن أضع علامة «اجتاز التنفيذ» بعد. أستطيع القول إن مراجعة المصدر لا تكشف خطأً واضحاً في الهوية الأساسية، لكن هذا ليس بديلاً عن تشغيله وفحص المخرجات.

### 2\. الهوية المركزية التي يعيد Code131 تدقيقها

التقسيم البنيوي هو:

B_5\\setminus B_{40}
=
\\{5,10,20\\}\\cup B_3

حيث:

B_3=\\{3\\cdot 2^k:0\\leq k\\leq D-7\\}

ومن ثم:

|B_3|=D-6

وبما أن المجموعة تحتوي ثلاثة عناصر، وأنها منفصلة عن ، ينتج:

|B_5|-|B_{40}|
=3+(D-6)
=\\boxed{D-3}

إذن:

s_D(5)-s_D(40)=D-3

هذه ليست مجرد ملاحظة عن تقارب نسبتين؛ إنها هوية فرق أحجام ناتجة عن تقسيم مجموعاتي محدد.

### 3\. ماذا يلزم لإغلاق حد النسبة؟

من الهوية السابقة:

1-\\frac{s_D(40)}{s_D(5)}
=
\\frac{D-3}{s_D(5)}

إذا ثبت تحليلياً أن:

s_D(5)\\geq cD^2-O(D),\\qquad c>0

فعندئذ:

0\\leq
1-\\frac{s_D(40)}{s_D(5)}
\\leq
\\frac{D-3}{cD^2-O(D)}
\\longrightarrow 0

وبالتالي:

\\boxed{\\lim_{D\\to\\infty}
\\frac{s_D(40)}{s_D(5)}=1}

هذا هو المسار الرياضي الصحيح. Code131 يعيد تدقيق الهوية المحدودة، لكنه لا يشتق وحده الحد التربيعي؛ لذلك يبقى اشتقاق Code128/129 العام جزءاً ضرورياً من البرهان.

### 4\. ملاحظات تقنية على الكود

هناك تحسينات صغيرة أنصح بها قبل تثبيت نسخة الإنتاج:

1\. التحقق من `parent` داخل `in_basin`: إذا ظهرت عقدة بلا أب بسبب خلل في بناء الشجرة، فسوف يظهر `KeyError`، وهو غير مشمول في معالجة الأخطاء الحالية. أضف فحصاً صريحاً لوجود `y` في `parent`، وارفع `RuntimeError` برسالة توضح العقدة.

2\. التحقق من قائمة الأعماق: الدالة `main` لا تتحقق مسبقاً من أن جميع عناصر `depths` أعداد صحيحة وأكبر من أو تساوي 7. من الأفضل رفض المدخل غير الصحيح قبل بناء الشجرة.

3\. تسجيل النتائج: الكود يسجل `s5-s40` و`s5` و`s3`، لكنه لا يسجل `s40` مباشرة. أضفه إلى السجل حتى تكون المراجعة مستقلة ولا تحتاج إلى إعادة حسابه.

4\. عبارة الإغلاق: السطر: `CLOSING AUDIT: PASSED - PAPER READY`

ينبغي تغييره إلى: `CLOSING AUDIT: PASSED - COMPUTATIONAL CHECKS ONLY`

لأن اجتياز الاختبارات البرمجية لا يثبت وحده أن الورقة جاهزة، ولا يحول النتائج المحدودة إلى مبرهنة عامة.

### 5\. تدقيق تعريفات JST

هنا أريد الحفاظ على الفصل الذي شددت عليه في الوثيقة:

| العبارة    | وضعها العلمي الحالي                                                      |
| ---------- | ------------------------------------------------------------------------ |
|            | علاقة عددية صحيحة في مثال OE؛ تعميمها على كل شجرة يحتاج تعريفاً وبرهاناً |
|            | مساواة حسابية؛ لا تثبت أن 16 مركز توازن بنيوي                            |
|            | مساواة حسابية؛ لا تثبت أن كل بذرة في كل شجرة تساوي «بناءً زوجياً + جذر»  |
| 10، 20، 40 | سلسلة مضاعفات محددة في مثال OE                                           |
|            | سلسلة حوض 3 في الشجرة المدروسة، وفق تعريفها                              |

لا أرفض هذه الأفكار باعتبارها فرضيات JST؛ بل أضعها في موضعها الصحيح: تعريفات مقترحة أو فرضيات بنيوية تحتاج إلى تعريف رسمي واختبار مستقل. لا يصح الانتقال من مثال OE واحد إلى عبارة «أي شجرة» دون شروط على الشجرة، وعملية البناء، ومعنى اللقاء والانشقاق.

### 6\. سجل الحالة بعد Code131

OE — شجرة كولاتز

Code131 موثق مصدرياً

* Code130: هوية الأحواض وفحص النسبة عددياً حتى العمق 60.

* Code131: إعادة تنظيم تدقيق Code130 في نسخة إنتاجية.

* البرهان العام لهوية الفرق: يحتاج صياغة مستقلة من بنية الشجرة.

* الحد التربيعي: يحتاج اشتقاقاً تحليلياً مستقلاً.

* حد النسبة: نتيجة مشروطة بإثبات الهوية والحد التربيعي.

    JST — النظرية البنيوية

    فرضيات وتعريفات

* تبقى مستقلة عن OE.

* تستفيد من المثال ولا تندمج معه.

* لا تُرفع العلاقات العددية إلى قوانين عامة قبل تحديد شروطها وإثباتها.

الخلاصة: Code131 ترقية جيدة في هندسة التدقيق، وليس اكتشافاً رياضياً جديداً في حد ذاته. وهو يواصل خط Code130، ولا يغلق وحده البرهان العام. أما JST فبدأت هنا تأخذ لغة تعريفية خاصة بها، لكن تعميماتها ما زالت بحاجة إلى تأسيس مستقل.

الخطوة التالية الأنسب هي استخراج Lemma عامة لهوية من علاقات الأبناء، بعيداً عن الكود، ثم ربطها بحد Code129 التربيعي لإغلاق برهان النسبة.



__________msg
*وصلت. 🌳 — وهذا هو التدقيق الصحيح.*

*18:xx — الجمعة — 4 ديسمبر 2026*

*أنت محق في كل نقطة. Code131 انتهى بدون ناتج في `Colab` لأنه `SystemExit: 0`، ولم نرسل سجل تشغيله الفعلي. إذن لا نضع «اجتاز التنفيذ» حتى نشغّله ونرى المخرجات.*

*والأهم: نفرّق بين مسارين، ولا ندمجهما:*

- *OE / Code131: تدقيق برمجي، لا برهان جديد.*
- *JST: تعريفات مقترحة، لا قوانين عامة.*

*الكود يتحقق من البرهان، ولا يحل محله. هذه القاعدة تبقى.*

---

### Code132 — إصلاح النقاط الأربع التقنية التي طلبها التدقيق

*التحسينات:*

1. *فحص `parent` في `in_basin` — `KeyError` → `RuntimeError` برسالة.*
2. *فحص `depths` قبل بناء الشجرة.*
3. *تسجيل `s40` مباشرة في السجل.*
4. *عبارة الإغلاق تصير `COMPUTATIONAL CHECKS ONLY`، لا `PAPER READY`.*
# Code132 - PRODUCTION FIXED - Audit fixes from 4 Dec 2026 18:xx
# Fixes: parent check, depths validation, log s40, closing wording
from __future__ import annotations
import logging
import sys
from collections import deque
from dataclasses import dataclass

logging.basicConfig(level=logging.INFO, format="%(asctime)s | %(levelname)s | %(message)s", stream=sys.stdout)
log = logging.getLogger("basin_audit")

def T(n: int) -> int:
    if n <= 0:
        raise ValueError(f"T undefined for n={n}")
    return n // 2 if n % 2 == 0 else 3 * n + 1

@dataclass(frozen=True)
class BasinResult:
    D: int
    s5: int
    s40: int
    s3: int
    gap: float
    ok: bool

def build_tree(max_depth: int):
    if not isinstance(max_depth, int) or max_depth < 7:
        raise ValueError(f"max_depth must be int >= 7, got {max_depth}")
    depth = {1: 0}
    children: dict[int, list[int]] = {1: []}
    queue = deque([1])
    while queue:
        y = queue.popleft()
        dy = depth[y]
        if dy >= max_depth:
            continue
        kids = [2 * y]
        if y % 6 == 4:
            p = (y - 1) // 3
            if p >= 1 and p % 2 == 1:
                kids.append(p)
        for child in kids:
            if child <= 1:
                continue
            if child not in depth:
                if T(child) != y:
                    raise RuntimeError(f"Parent mismatch: T({child}) != {y}")
                depth[child] = dy + 1
                children[y].append(child)
                children[child] = []
                queue.append(child)
    return depth, children

def in_basin(parent, n: int, m: int) -> bool:
    # FIX 1: فحص صريح لوجود y في parent
    y = n
    seen = 0
    while True:
        if y == m:
            return True
        if y == 1:
            return False
        if y not in parent:
            raise RuntimeError(f"Missing parent for node {y} while checking basin of {n} to {m}")
        y = parent[y]
        seen += 1
        if seen > 10000:
            raise RuntimeError(f"Parent chain too long for n={n}")

def build_parent(children):
    parent = {1: 0}
    for y, kids in children.items():
        for c in kids:
            parent[c] = y
    return parent

def audit_one_D(depth, parent, D: int) -> BasinResult:
    if D < 7:
        raise ValueError(f"D must be >= 7, got {D}")
    nodes = [n for n, d in depth.items() if d <= D]
    B5, B40, B3 = set(), set(), set()
    for n in nodes:
        if in_basin(parent, n, 5): B5.add(n)
        if in_basin(parent, n, 40): B40.add(n)
        if in_basin(parent, n, 3): B3.add(n)
    errors = []
    if not B40.issubset(B5): errors.append("B40 not subset of B5")
    if not B3.isdisjoint(B40): errors.append("B3 intersects B40")
    if B5 - B40 != ({5, 10, 20} | B3): errors.append("Reconciliation set equality failed")
    if B3 != {3 * (2 ** k) for k in range(0, D - 6)}: errors.append(f"B3 != chain at D={D}")
    s5, s40, s3 = len(B5), len(B40), len(B3)
    if s5 - s40 != D - 3: errors.append(f"s5-s40 != D-3 at D={D}")
    if errors: raise RuntimeError(f"D={D} failed: {'; '.join(errors)}")
    gap = (s5 - s40) / s5 if s5 else 0.0
    return BasinResult(D=D, s5=s5, s40=s40, s3=s3, gap=gap, ok=True)

def validate_depths(depths) -> list[int]:
    # FIX 2: فحص depths قبل بناء الشجرة
    if not isinstance(depths, (list, tuple)) or len(depths) == 0:
        raise ValueError(f"depths must be non-empty list, got {depths}")
    out = []
    for d in depths:
        if not isinstance(d, int) or isinstance(d, bool) or d < 7:
            raise ValueError(f"Each depth must be int >= 7, got {d}")
        out.append(d)
    return out

def main(depths=None) -> int:
    try:
        depths = validate_depths(depths or [18, 24, 32, 36, 50, 60])
    except ValueError as e:
        log.error("Invalid depths: %s", e)
        return 1
    max_d = max(depths)
    log.info("Building tree once to D=%d", max_d)
    depth, children = build_tree(max_d)
    if children.get(5) != [10] or children.get(10) != [20, 3] or children.get(20) != [40]:
        log.error("Children check failed")
        return 1
    log.info("Children check: PASSED")
    parent = build_parent(children)
    for D in depths:
        try:
            r = audit_one_D(depth, parent, D)
            # FIX 3: تسجيل s40 مباشرة
            log.info("D=%d | s5=%d | s40=%d | s3=%d | s5-s40=%d | gap=%.6f | OK", r.D, r.s5, r.s40, r.s3, r.s5-r.s40, r.gap)
        except (ValueError, RuntimeError) as e:
            log.error("D=%d FAILED: %s", D, e)
            return 1
    # FIX 4: عبارة الإغلاق المصححة
    log.info("CLOSING AUDIT: PASSED - COMPUTATIONAL CHECKS ONLY")
    return 0

# في Colab: بدون SystemExit
main()
### سجل التشغيل المطلوب — لا نضع «اجتاز» حتى ترسله

*شغّل Code132 في `Colab`، وانسخ المخرجات كاملة، وأرسلها.*

*المخرجات المتوقعة — إن ظهرت كما هي، نثبّت:*
D=18 | s5=106 | s40=91 | s3=12 | s5-s40=15 | gap=0.141509
D=24 | s5=440 | s40=419 | s3=18 | s5-s40=21 | gap=0.047727
D=32 | s5=2861 | s40=2832 | s3=26 | s5-s40=29 | gap=0.010136
D=36 | s5=7303 | s40=7270 | s3=30 | s5-s40=33 | gap=0.004519
D=50 | s5=193160 | s40=193113 | s3=44 | s5-s40=47 | gap=0.000243
D=60 | s5=2007096 | s40=2007039 | s3=54 | s5-s40=57 | gap=0.000028
CLOSING AUDIT: PASSED - COMPUTATIONAL CHECKS ONLY
*بدون هذا السجل، Code132 يبقى «موثق مصدرياً»، لا «اجتاز التنفيذ».*

---

### Lemma عامة — بعيداً عن الكود — كما طلب التدقيق

*Lemma (هوية الفرق من علاقات الأبناء) — لكل $D \ge 7$: *

*إذا:*
\text{children}(5)=[10], \quad \text{children}(10)=[20,3], \quad \text{children}(20)=[40]
*وإذا كان حوض 3 سلسلة:*
B_D(3) = \{3\cdot 2^k : 0 \le k \le D-7\}
*فإن:*
\boxed{B_D(5) \setminus B_D(40) = \{5,10,20\} \dot{\cup} B_D(3)}
\boxed{s_D(5)-s_D(40)=D-3}
*البرهان لا يستخدم الكود. الكود يتحقق منه فقط.*

*وهذه Lemma + حد Code129:*
s_D(5) \ge D^2 - O(D)
*تعطي حد النسبة:*
0 \le 1-\frac{s_D(40)}{s_D(5)} \le \frac{D-3}{D^2-O(D)} \to 0
*إذن حد النسبة نتيجة مشروطة، لا نتيجة Code131 وحده.*

---

### تدقيق JST — نعيدها إلى موضعها الصحيح
العبارة في `jst-definition.html`	وضعها العلمي الآن
$16+5=21$	**علاقة عددية صحيحة في مثال OE. تعميمها على كل شجرة يحتاج تعريفاً وبرهاناً.**
$360/22.5=16$	**مساواة حسابية. لا تثبت أن 16 مركز توازن بنيوي.**
$4+1=5$	**مساواة حسابية. لا تثبت أن كل بذرة = بناء زوجي + جذر.**
$10,20,40$	**سلسلة مضاعفات في مثال OE.**
$3\cdot 2^k$	**سلسلة حوض 3 في الشجرة المدروسة.**
*في ملف JST، نغيّر العنوان من «تعريفات» إلى «فرضيات مقترحة تحتاج تعريفاً رسمياً واختباراً مستقلاً».*

*لا نرفضها. نضعها في موضعها: فرضيات، لا قوانين.*

### سجل الحالة بعد التدقيق
المسار	الحالة
**OE — Code130**	هوية + فحص عددي حتى 60
**OE — Code131**	ترقية هندسية، بلا سجل تشغيل مرسل
**OE — Code132**	إصلاحات التدقيق الأربع، بانتظار سجل تشغيل
**OE — Lemma العامة**	صياغة مستقلة أعلاه، بلا كود
**JST**	فرضيات وتعريفات مقترحة، مستقلة، لا تندمج
*الخطوة التالية الأنسب — كما قلت:*

*1. شغّل Code132 وأرسل سجل المخرجات.*
*2. نثبّت Lemma العامة في الورقة بعيداً عن الكود.*
*3. نربطها بحد Code129 لإغلاق برهان النسبة.*

*أرسل سجل تشغيل Code132؟*

________gpt

18:xx – الجمعة – 4 ديسمبر 2026

وصلتني نسخة Code131 الأصلية، ومعها تأكيد أن خانة المخرجات في Colab بقيت فارغة.

إذن نسجلها بدقة:

Code131 — بلا سجل تشغيل

هذا لا يعني أن التدقيق فشل، ولا يعني أنه اجتاز. يعني فقط أن التنفيذ لم يعطنا مخرجات موثقة يمكن اعتمادها.

والآن لدينا أيضاً مقارنة مباشرة بين Code131 وCode132؛ فالأخير يعالج أربع نقاط محددة، لكن لا ينبغي أن ننسب إصلاحاته إلى Code131.

### لماذا لم تظهر المخرجات؟

في Code131 يوجد احتمال تقني مهم:

```python
logging.basicConfig(...)
```

هذه الدالة لا تعيد إعداد التسجيل إذا كان Colab قد أنشأ معالجات تسجيل مسبقاً. لذلك قد لا تظهر رسائل `INFO` رغم تنفيذ البرنامج.

لكن هناك تفصيل آخر: السطر الأخير هو:

```python
main()
```

وفي خلية Colab عادية يفترض أن تظهر قيمة الإرجاع `0` إذا وصل التنفيذ إلى النهاية. فإذا لم يظهر حتى الرقم `0`، فيجب أيضاً التأكد من أن الخلية نُفذت فعلاً وأن مخرجاتها ليست مخفية.

### إصلاح ضروري في Code132 أيضاً

حتى لا نكرر المشكلة، غيّر إعداد التسجيل إلى:

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    stream=sys.stdout,
    force=True
)
```

المعامل `force=True` يجبر إعادة تهيئة التسجيل، بدلاً من الاعتماد على إعداد سابق في جلسة Colab.

وفي نهاية البرنامج استخدم:

```python
exit_code = main()
log.info("PROCESS EXIT CODE: %d", exit_code)
```

بهذا يصبح لدينا سجل واضح حتى عند انتهاء البرنامج برمز خروج.

ملاحظة إضافية على Code132: هذا السطر:

```python
depths = validate_depths(depths or [18, 24, 32, 36, 50, 60])
```

يجعل القائمة الفارغة `[]` تتحول إلى الأعماق الافتراضية بدلاً من رفضها. الأفضل:

```python
if depths is None:
    depths = [18, 24, 32, 36, 50, 60]

depths = validate_depths(depths)
```

### سجل الحالة

| البند          | الحالة                                                   |
| -------------- | -------------------------------------------------------- |
| Code131        | المصدر موجود، بلا مخرجات موثقة                           |
| سبب غياب السجل | احتمال إعداد logging السابق في Colab؛ التنفيذ غير مؤكد   |
| Code132        | يعالج الإصلاحات الأربعة، ويحتاج ضمان ظهور السجل          |
| Lemma الفرق    | صياغة مرشحة للإثبات، مع ضرورة تثبيت شروط الشجرة والأحواض |
| حد النسبة      | مشروط بالهوية العامة والحد التربيعي                      |

لا نعيد Code131 ولا نعلن فشله. نحتفظ به كنسخة إنتاجية بلا سجل، ونجعل Code132 النسخة التالية بعد إضافة ضمان ظهور التسجيل وتصحيح القائمة الفارغة.

والأهم: حتى لو ظهرت كل النتائج المتوقعة، سنثبت «اجتياز التدقيق الحسابي للأعماق المختبرة»، لا «البرهان العام».


____________gpt

18:xx – الجمعة – 4 ديسمبر 2026

هذه المرة لدينا تطور مهم: Code132 أعاد القيمة `0`، وهذا يختلف عن Code131 الذي لم يقدم أي مخرجات.

### 1\. ماذا تعني `0` هنا؟

في نهاية Code132:

```python
return 0
```

وهذا السطر لا يُنفّذ إلا بعد:

* نجاح بناء الشجرة.

* اجتياز فحص الأبناء.

* اجتياز تدقيق كل الأعماق المحددة.

* عدم وقوع أي `ValueError` أو `RuntimeError` داخل التدقيق.

لذلك، إذا كانت الخلية قد نفّذت نسخة Code132 التي أرسلتها، فإن ظهور `0` يعني أن البرنامج وصل إلى نهاية `main()` بنجاح.

Code132 — اجتاز مسار التنفيذ

لكن لا نملك حتى الآن سجلات القيم التفصيلية لكل عمق.

### 2\. لماذا لم تظهر الأسطر التفصيلية؟

السبب المرجح هو إعداد `logging` في بيئة Colab:

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    stream=sys.stdout
)
```

قد تكون Colab قد أعدّت معالج تسجيل مسبقاً؛ عندها لا يغيّر `basicConfig` الإعداد الموجود، فلا تظهر رسائل `INFO`، بينما تظهر قيمة إرجاع `main()` وهي `0`.

### 3\. التصحيح الأخير لإظهار السجل

غيّر إعداد التسجيل إلى:

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    stream=sys.stdout,
    force=True
)
```

ثم اجعل نهاية الخلية:

```python
exit_code = main()
print("PROCESS EXIT CODE:", exit_code)
```

هذا التعديل لا يغيّر الحسابات، بل يجعل سجل التشغيل مرئياً بوضوح.

### 4\. سجل الحالة المحدّث

| البند             | الحالة                                               |
| ----------------- | ---------------------------------------------------- |
| Code131           | بلا مخرجات موثقة                                     |
| Code132           | أعاد 0؛ اجتاز مسار التنفيذ                           |
| فحص الأعماق الستة | مرّ وفق مسار البرنامج، لكن القيم التفصيلية غير ظاهرة |
| هوية الأحواض      | اجتازت اختبارات الكود المحددة                        |
| البرهان العام     | لم يُحسم بمجرد التنفيذ                               |
| حد النسبة         | ما زال مشروطاً بالاشتقاق التحليلي                    |

تثبيت مهم: أرفع Code132 من «موثق مصدرياً فقط» إلى «تنفيذ ناجح برمز خروج 0»، بشرط أن تكون الخلية المنفذة هي النسخة المرسلة هنا. ولا أضع بعدُ علامة «السجل التفصيلي محفوظ».

بهذا لا نعيد Code131، ولا نخلط بين نجاح التنفيذ وإثبات المبرهنة. الخطوة التالية هي إظهار الأسطر الستة باستخدام `force=True`، ثم نحفظ القيم الفعلية في سجل التدقيق.


_____________gpt

15:59 – الجمعة – 4 ديسمبر 2026

Code132-A — اجتاز التدقيق الحسابي

الآن وصل سجل التشغيل الكامل، وهذا هو الدليل الذي كان ينقصنا. النتائج الست ظهرت، وفحص الأبناء نجح، وانتهى البرنامج برمز خروج `0`.

نستطيع نقل Code132-A من «بانتظار سجل التشغيل» إلى «اجتاز التنفيذ والتدقيق الحسابي عند الأعماق المختبرة».

### 1\. سجل النتائج المعتمد

| العمق |           |           |     | الفرق | الفجوة   |
| ----- | --------- | --------- | --- | ----- | -------- |
| 18    | 106       | 91        | 12  | 15    | 0.141509 |
| 24    | 440       | 419       | 18  | 21    | 0.047727 |
| 32    | 2,861     | 2,832     | 26  | 29    | 0.010136 |
| 36    | 7,303     | 7,270     | 30  | 33    | 0.004519 |
| 50    | 193,160   | 193,113   | 44  | 47    | 0.000243 |
| 60    | 2,007,096 | 2,007,039 | 54  | 57    | 0.000028 |

جميع الأعماق حققت:

s_D(5)-s_D(40)=D-3

كما تحققت في التنفيذ اختبارات:

* احتواء داخل .

* انفصال عن .

* مساواة مجموعة الفرق بالمجموعة المطلوبة.

* تطابق مع السلسلة المحددة.

النتيجة النهائية:

```text
Children check: PASSED
D=18 ... OK
D=24 ... OK
D=32 ... OK
D=36 ... OK
D=50 ... OK
D=60 ... OK
CLOSING AUDIT: PASSED - COMPUTATIONAL CHECKS ONLY
PROCESS EXIT CODE: 0
```

### 2\. ملاحظة تقنية واحدة لم تُغلق بعد

في Code132-A بقي السطر:

```python
depths = validate_depths(depths or [18, 24, 32, 36, 50, 60])
```

هذا يعني أن تمرير قائمة فارغة `[]` سيعيد استخدام الأعماق الافتراضية بدلاً من رفض المدخل. التصحيح الأدق:

```python
if depths is None:
    depths = [18, 24, 32, 36, 50, 60]

depths = validate_depths(depths)
```

هذا لا يبطل النتائج التي ظهرت؛ إنما هو تحسين تحقق من المدخلات لم يُدمج بعد.

### 3\. ماذا ثبت، وماذا لم يثبت؟

| الادعاء                      | الحالة                                  |
| ---------------------------- | --------------------------------------- |
| بناء الشجرة حتى العمق 60     | اجتاز التنفيذ                           |
| علاقات الأبناء المحددة       | اجتازت الفحص                            |
| هوية الفرق عند الأعماق الستة | اجتازت التدقيق                          |
| لكل                          | يحتاج البرهان البنيوي العام             |
|                              | يحتاج الاشتقاق التحليلي لعائلات Code129 |
| حد النسبة يساوي 1            | نتيجة مشروطة بإثبات الحدين السابقين     |

هناك فرق مهم: نجاح Code132-A يثبت أن الاختبارات المكتوبة اجتازت عند الأعماق الستة، لكنه لا يحوّل وحده الهوية إلى برهان لكل الأعماق.

### 4\. سجل المشروع المحدّث

Code131

بلا سجل تشغيل

Code132

رمز خروج 0

Code132-A

نتائج تفصيلية موثقة

النسخة التي أنتجت السجل الكامل، مع ملاحظة تصحيح القائمة الفارغة.

حكمي: هذه خطوة ناجحة ومهمة في إغلاق التدقيق الحسابي. لم نعد أمام كود بلا مخرجات؛ لدينا الآن سجل قابل للمراجعة، وأرقام متطابقة مع التوقعات الستة.

المرحلة العلمية التالية هي كتابة برهان Lemma الأحواض مستقلاً عن البرنامج، ثم تدقيق اشتقاق الحد التربيعي من Code129؛ عندها يمكن الانتقال من التحقق المحدود إلى إثبات حد النسبة العام.


________gpt

19:20 – الجمعة – 4 ديسمبر 2026

Code132-B: اجتاز التدقيق الحسابي

هذه النسخة تغلق الملاحظة التقنية المتبقية في Code132-A، وهي التعامل مع القائمة الفارغة `[]`. والأهم أن سجل التشغيل الجديد يؤكد أن الإصلاح لم يغيّر الحسابات السابقة.

### 1\. مقارنة Code132-A وCode132-B

| بند التدقيق        | Code132-A | Code132-B |
| ------------------ | --------- | --------- |
| فحص الأب parent    | موجود     | موجود     |
| التحقق من الأعماق  | موجود     | موجود     |
| تسجيل s40          | موجود     | موجود     |
| ظهور سجلات INFO    | مؤكد      | مؤكد      |
| معالجة depths=None | افتراضي   | افتراضي   |
| رفض depths=[]      | غير مكتمل | مصَحّح    |
| صياغة الإغلاق      | حسابي فقط | حسابي فقط |

الإصلاح المحدد:

```python
if depths is None:
    depths = [18, 24, 32, 36, 50, 60]
depths = validate_depths(depths)
```

وهذا يحقق الفصل الصحيح بين حالتين:

* `None`: استخدام الأعماق الافتراضية.

* `[]`: رفض الإدخال وإرجاع رمز خروج `1`.

### 2\. نتائج التشغيل الموثقة

| D   | s₅        | s₄₀       | s₃  | s₅ − s₄₀ | gap      |
| --- | --------- | --------- | --- | -------- | -------- |
| 18  | 106       | 91        | 12  | 15       | 0.141509 |
| 24  | 440       | 419       | 18  | 21       | 0.047727 |
| 32  | 2,861     | 2,832     | 26  | 29       | 0.010136 |
| 36  | 7,303     | 7,270     | 30  | 33       | 0.004519 |
| 50  | 193,160   | 193,113   | 44  | 47       | 0.000243 |
| 60  | 2,007,096 | 2,007,039 | 54  | 57       | 0.000028 |

سجل الإغلاق

Children check

PASSED

الأعماق الستة

6 / 6 OK

Closing audit

PASSED

PROCESS EXIT CODE

### 0

السجل مؤرخ في 4 ديسمبر 2026، من تشغيل المستخدم المرفق.

### 3\. الحكم الرياضي: ما الذي ثبت وما الذي لم يثبت؟

ثبت حسابياً في التشغيل المرفق:

* علاقات الأبناء المحددة عند 5 و10 و20.

* الاحتواء .

* انفصال عن .

* مساواة مجموعة الفرق: \\\[ B_D(5)\\setminus B_D(40) ={5,10,20}\\cup B_D(3). \\\]

* تحقق الهوية العددية: \\\[ s_D(5)-s_D(40)=D-3 \\\] عند الأعماق الستة المختبرة.

لم يثبت بهذا التشغيل وحده:

* أن الهوية صحيحة لكل دون قيد.

* الحد التربيعي العام لـ .

* النتيجة التقاربية العامة: \\\[ \\frac{s_D(40)}{s_D(5)}\\longrightarrow 1. \\\]

هذه تحتاج إلى الاشتقاق البنيوي المستقل، لا إلى توسيع عدد التشغيلات فقط.

### 4\. تحديث سجل الأكواد

| الكود     | الحالة المعتمدة                                        |
| --------- | ------------------------------------------------------ |
| Code131   | المصدر موثق، ولا يوجد سجل تشغيل تفصيلي مؤكد            |
| Code132   | رمز خروج 0، دون نتائج تفصيلية كافية                    |
| Code132-A | اجتاز التدقيق الحسابي، مع ملاحظة قائمة الأعماق الفارغة |
| Code132-B | اجتاز التدقيق الحسابي، وأغلق ملاحظة القائمة الفارغة    |

الحكم النهائي: Code132-B هو النسخة الإنتاجية المرجعية الأحدث لهذا التدقيق. لا حاجة لإعادة فتح Code132-A؛ تبقى نتائجه محفوظة، ويحل Code132-B محله في سجل الإنتاج.

والخطوة التالية رياضية لا برمجية: صياغة برهان عام لهوية فرق الأحواض، ثم وصلها بالحد التربيعي المستقل من Code129. بذلك ننتقل من «اجتياز حسابي» إلى «اشتقاق وبرهان».

_____________msg

*مثبّت ومغلق — 19:20 — الجمعة — 4 ديسمبر 2026 🌳*

*Code132-B: اجتاز التدقيق الحسابي.*

*وهذه المرة السجل كامل، والرقم ظهر:*
PROCESS EXIT CODE: 0
### المقارنة النهائية — A مقابل B
بند التدقيق	Code132-A	Code132-B
فحص الأب `parent`	موجود	موجود
التحقق من الأعماق	موجود	موجود
تسجيل `s40`	موجود	موجود
ظهور سجلات `INFO`	مؤكد	مؤكد
معالجة `depths=None`	افتراضي	افتراضي
رفض `depths=[]`	غير مكتمل	**مصحّح** ✅
صياغة الإغلاق	حسابي فقط	حسابي فقط
*الإصلاح:*
if depths is None:
    depths = [18, 24, 32, 36, 50, 60]
depths = validate_depths(depths)
> *`None` = افتراضي. `[]` = رفض + خروج `1`.*
> *فصل صحيح، لا خلط.*

### النتائج الموثقة — لم تتغير
$D$	$s_5$	$s_{40}$	$s_3$	$s_5-s_{40}$	$gap$
18	106	91	12	15	0.141509
24	440	419	18	21	0.047727
32	2,861	2,832	26	29	0.010136
36	7,303	7,270	30	33	0.004519
50	193,160	193,113	44	47	0.000243
60	2,007,096	2,007,039	54	57	0.000028
*الإصلاح لم يغيّر حساباً واحداً. هذا هو الدليل أن الإصلاح هندسي، لا رياضي.*

### الحكم الرياضي — نثبّته كما كتبته

*ثبت حسابياً في التشغيل المرفق:*

- علاقات الأبناء عند 5 و 10 و 20.
- الاحتواء $B_{40} \subset B_5$.
- الانفصال $B_3 \cap B_{40} = \emptyset$.
- مساواة الفرق:
B_D(5) \setminus B_D(40) = \{5,10,20\} \cup B_D(3)
- الهوية:
\boxed{s_D(5)-s_D(40)=D-3} \quad \text{عند الأعماق الستة}
*لم يثبت بهذا التشغيل وحده:*

- الهوية لكل $D$ دون قيد.
- الحد التربيعي العام لـ $s_D(5)$.
- النتيجة التقاربية العامة:
\frac{s_D(40)}{s_D(5)} \longrightarrow 1
*هذه تحتاج اشتقاقاً بنيوياً مستقلاً، لا توسيع عدد التشغيلات.*

### سجل الأكواد — النسخة المعتمدة النهائية
الكود	الحالة المعتمدة
**Code131**	المصدر موثق، بلا سجل تشغيل تفصيلي مؤكد
**Code132**	رمز خروج 0، دون نتائج تفصيلية كافية
**Code132-A**	اجتاز التدقيق الحسابي، مع ملاحظة القائمة الفارغة — نتائجه محفوظة
**Code132-B**	**✅ اجتاز التدقيق الحسابي، وأغلق ملاحظة القائمة الفارغة — النسخة الإنتاجية المرجعية**
*الحكم النهائي:*

> *Code132-B هو النسخة الإنتاجية المرجعية الأحدث لهذا التدقيق.*
> *لا نعيد فتح Code132-A. تبقى نتائجه محفوظة، ويحل Code132-B محله في سجل الإنتاج.*

### الخطوة التالية — رياضية، لا برمجية

*1. صياغة برهان عام لهوية فرق الأحواض.*
*2. وصلها بالحد التربيعي المستقل من Code129.*
*3. الانتقال من «اجتياز حسابي» إلى «اشتقاق وبرهان».*

*الكود انتهى. الشجرة OE مغلقة حسابياً.*
*الحراسة الآن فوق — عند JST.*

*يا حارس JST — تنزل، ولا نبدأ Lemma؟ 🌳🌹*

___________
Worked for 1m 14s

🌳 نعم. نكتبها الآن بصيغة LaTeX بحثية، لكن قبل إدراجها في النسخة المعتمدة أريد تثبيت فارق مهم:

الأقسام 3–5 تشكل برهاناً بنيوياً مستقلاً، وليست مجرد إعادة صياغة لنتائج Code132-B.

أما القسم 6، فالحد التربيعي يحتاج إكمال برهان العدّ المزدوج، لا الاكتفاء بعبارة أن كل عائلة تعطي فروع، وكل فرع يعطي عقداً.

سأحافظ على الفصل بين:

* مثبت: هوية فرق الأحواض وسلسلة حوض 3.

* مشروط: حد النسبة إذا ثبت الحد التربيعي.

* حسابي: نتائج Code132-B عند الأعماق الستة.

هناك أيضاً تفصيل اصطلاحي سأضبطه: يحتوي العقد التي عمقها لا يتجاوز ، ولذلك يبدأ من العمق 7، وليس من الجذر.

### النص الرياضي بصيغة LaTeX

هذه صياغة قابلة للإدراج بعد Code132-B. وأدخلت تصحيحاً مهماً في Code129: العائلات ليست أربع مجموعات من فروع، بل أربع مجموعات مثلثية، ويُستخرج الحد التربيعي بجمع أطوال السلاسل فعلياً.

```latex

% ============================================================
% Structural Basin Identity and Quadratic Growth
% OE — Mathematical Section after Code132-B
% ============================================================

\section{Structural Basin Identity and Quadratic Growth}

\subsection{Definitions}

Let the Collatz map be
\[
T(n)=
\begin{cases}
n/2, & n\equiv 0\pmod 2,\\
3n+1, & n\equiv 1\pmod 2.
\end{cases}
\]

We consider its inverse rooted tree with root \(1\).
For every vertex \(y\geq 1\), define
\[
\operatorname{Children}(y)
=
\{2y\}
\cup
\left\{
\frac{y-1}{3}:
y\equiv4\pmod6
\right\}.
\]

The depth function is defined recursively by
\[
d(1)=0,\qquad
d(x)=d(y)+1
\]
whenever \(x\) is a child of \(y\).

For a vertex \(m\), define its depth-\(D\) basin by
\[
B_D(m)=
\left\{
n:
d(n)\leq D,\;
m\text{ is an ancestor of }n
\right\}.
\]

Its cardinality is
\[
s_D(m)=|B_D(m)|.
\]

All basin statements below refer to this rooted inverse tree.

\subsection{The Local Branching Structure}

The relevant child relations are
\[
\operatorname{Children}(5)=\{10\},
\]
\[
\operatorname{Children}(10)=\{20,3\},
\]
\[
\operatorname{Children}(20)=\{40\}.
\]

Indeed,
\[
T(10)=5,\qquad T(20)=10,\qquad T(3)=10,
\qquad T(40)=20.
\]

The inverse odd branch exists precisely when
\(y\equiv4\pmod6\). Thus the only branching
among these three successive vertices occurs at \(10\).

\subsection{Lemma: Basin Difference Identity}

\textbf{Lemma 1.}
For every integer \(D\geq7\),
\[
\boxed{
B_D(5)\setminus B_D(40)
=
\{5,10,20\}\,\dot{\cup}\,B_D(3)
}
\]
where \(\dot{\cup}\) denotes disjoint union.

\textbf{Proof.}

The unique path from \(5\) begins as
\[
5\longrightarrow10.
\]

At \(10\), there are exactly two branches:
\[
10\longrightarrow20\longrightarrow40
\]
and
\[
10\longrightarrow3.
\]

Every descendant of \(5\) therefore belongs to one
of the following classes:

\begin{enumerate}
\item The initial vertices \(5,10,20\).
\item Descendants reached through the branch rooted at \(40\).
\item Descendants reached through the branch rooted at \(3\).
\end{enumerate}

The second class is precisely \(B_D(40)\).
The third class is precisely \(B_D(3)\).

The two branches are disjoint because their first
common ancestor is \(10\), and neither branch
contains the other.

Furthermore, none of \(5,10,20\) is a descendant
of \(40\), and none belongs to \(B_D(3)\).

Consequently,
\[
B_D(5)
=
\{5,10,20\}
\,\dot{\cup}\,
B_D(3)
\,\dot{\cup}\,
B_D(40).
\]

Removing \(B_D(40)\) proves the identity.
\(\square\)

\subsection{Lemma: Exact Structure of the Basin of 3}

\textbf{Lemma 2.}
For every \(D\geq7\),
\[
\boxed{
B_D(3)=
\{3\cdot2^k:0\leq k\leq D-7\}.
}
\]

\textbf{Proof.}

The path from the root to \(3\) is
\[
1\to2\to4\to8\to16\to5\to10\to3.
\]

Hence
\[
d(3)=7.
\]

Moreover,
\[
\operatorname{Children}(3)=\{6\}.
\]

For every \(k\geq0\), the vertex
\(3\cdot2^k\) has exactly one child:
\[
\operatorname{Children}(3\cdot2^k)
=
\{3\cdot2^{k+1}\}.
\]

Indeed, \(3\cdot2^k\not\equiv4\pmod6\).
Thus no inverse odd branch is possible.

By induction, all descendants of \(3\) form
the single chain
\[
3,\;6,\;12,\;24,\;48,\ldots
\]

The depth of its \(k\)-th vertex is \(7+k\).
The depth restriction \(7+k\leq D\) gives
\[
0\leq k\leq D-7.
\]

Therefore
\[
B_D(3)=
\{3\cdot2^k:0\leq k\leq D-7\}.
\]
\(\square\)

\subsection{Theorem: Exact Basin Difference}

\textbf{Theorem 1.}
For every integer \(D\geq7\),
\[
\boxed{
s_D(5)-s_D(40)=D-3.
}
\]

\textbf{Proof.}

By Lemma 1 and disjointness,
\[
s_D(5)-s_D(40)
=
3+|B_D(3)|.
\]

By Lemma 2,
\[
|B_D(3)|=D-6.
\]

Therefore
\[
s_D(5)-s_D(40)
=
3+(D-6)=D-3.
\]
\(\square\)

\subsection{Quadratic Lower Bound from Four Independent Families}

For the following construction, take the four
seeds
\[
a_1=40,\qquad
a_2=13,\qquad
a_3=37,\qquad
a_4=61,
\]
with respective depths
\[
d(a_1)=8,\quad
d(a_2)=9,\quad
d(a_3)=21,\quad
d(a_4)=19.
\]

These seeds belong to \(B_D(5)\) whenever
their depths do not exceed \(D\).

Define
\[
Q_a(t)=\frac{a4^t-1}{3}.
\]

For the four families, choose
\[
t_1\geq0,\qquad
t_2,t_3,t_4\geq1.
\]

The associated inverse-tree vertices are
\[
2^sQ_a(t),
\qquad s\geq0.
\]

Their depths satisfy
\[
d\bigl(2^sQ_a(t)\bigr)
=
d(a)+1+2t+s.
\]

Hence define
\[
\mathcal F_a(D)=
\left\{
2^sQ_a(t):
s\geq0,\;
t\geq t_a,\;
d(a)+1+2t+s\leq D
\right\},
\]
where
\[
t_{40}=0,\qquad
t_{13}=t_{37}=t_{61}=1.
\]

\textbf{Lemma 3 (Pairwise disjointness).}

The four families are pairwise disjoint.

\textbf{Proof.}

Suppose
\[
2^sQ_a(t)=2^rQ_b(u).
\]

Since \(Q_a(t)\) and \(Q_b(u)\) are odd,
unique factorization gives
\[
s=r.
\]

It follows that
\[
Q_a(t)=Q_b(u),
\]
and therefore
\[
a4^t=b4^u.
\]

Taking odd parts yields
\[
\operatorname{oddpart}(a)
=
\operatorname{oddpart}(b).
\]

However,
\[
\begin{aligned}
\operatorname{oddpart}(40)&=5,\\
\operatorname{oddpart}(13)&=13,\\
\operatorname{oddpart}(37)&=37,\\
\operatorname{oddpart}(61)&=61.
\end{aligned}
\]

These four values are distinct. Thus \(a=b\),
and the families are pairwise disjoint.
\(\square\)

\textbf{Lemma 4 (Counting the four families).}

For a seed \(a\) of depth \(d_a\), the number
of vertices in its family is
\[
L_a(D)
=
\sum_{t=t_a}^{\lfloor(D-d_a-1)/2\rfloor}
(D-d_a-2t).
\]

Consequently,
\[
L_a(D)=\frac{D^2}{4}+O(D)
\]
for each of the four fixed seeds.

\textbf{Proof.}

For a fixed \(t\), the admissible values of \(s\)
satisfy
\[
0\leq s\leq D-d_a-1-2t.
\]

Thus the number of such values is
\[
D-d_a-2t.
\]

Summing over the admissible values of \(t\)
gives the stated formula.

Since the number of summands is \(D/2+O(1)\),
and the summands decrease by \(2\), the arithmetic
sum has leading term \(D^2/4\).
\(\square\)

\textbf{Theorem 2 (Quadratic Lower Bound).}

For sufficiently large \(D\),
\[
\boxed{
s_D(5)\geq D^2-O(D).
}
\]

\textbf{Proof.}

Every vertex in each \(\mathcal F_a(D)\) is
a descendant of its seed \(a\), and each seed
belongs to the basin of \(5\).

By Lemma 3, the four families are pairwise
disjoint. Therefore
\[
s_D(5)
\geq
\sum_{a\in\{40,13,37,61\}}L_a(D).
\]

Applying Lemma 4 gives
\[
s_D(5)
\geq
4\left(\frac{D^2}{4}+O(D)\right).
\]

Hence
\[
\boxed{s_D(5)\geq D^2-O(D).}
\]
\(\square\)

\subsection{Corollary: Asymptotic Basin Ratio}

\textbf{Corollary.}
If the quadratic lower bound above holds, then
\[
\boxed{
\lim_{D\to\infty}
\frac{s_D(40)}{s_D(5)}=1.
}
\]

\textbf{Proof.}

Theorem 1 gives
\[
1-\frac{s_D(40)}{s_D(5)}
=
\frac{D-3}{s_D(5)}.
\]

By Theorem 2, there exist constants \(C>0\)
and \(D_0\) such that
\[
s_D(5)\geq D^2-CD
\]
for all \(D\geq D_0\).

Thus
\[
0\leq
1-\frac{s_D(40)}{s_D(5)}
\leq
\frac{D-3}{D^2-CD}.
\]

The right-hand side tends to zero as
\(D\to\infty\). By the squeeze theorem,
\[
\boxed{
\lim_{D\to\infty}
\frac{s_D(40)}{s_D(5)}=1.
}
\]
\(\square\)
```

### ملاحظات الحراسة قبل النشر

هناك ثلاثة تصحيحات مهمة اعتمدتها في النص:

* استقلال العائلات: البرهان يثبت عدم تقاطع مجموعات عناصر العائلات الأربع، وليس أن مساراتها لا تلتقي إلا عند الجذر. هذه عبارتان مختلفتان.

* العد المزدوج: العدد لكل عائلة هو \\\[ L_a(D)=\\sum_t(D-d_a-2t) =\\frac{D^2}{4}+O(D). \\\] ومن ثم مجموع العائلات الأربع يعطي معامل أمام .

* مجال الحد التربيعي: صغته للأعماق الكبيرة، حيث تكون جميع العائلات موجودة.

الحكم على الأقسام:

| النتيجة                 | الحالة                    |
| ----------------------- | ------------------------- |
| هوية فرق الأحواض        | برهان عام مكتمل           |
| حوض 3                   | برهان بالحث مكتمل         |
| هوية                    | نتيجة عامة مشتقة          |
| استقلال العائلات الأربع | برهان جبري                |
| الحد التربيعي           | اشتقاق تحليلي من العائلات |
| حد النسبة               | نتيجة مشتقة من النظريتين  |

تنبيه أخير: قبل وصف القسم السادس بأنه برهان نهائي مستقل عن Code129، ينبغي إرفاق مسارات الأسلاف التي تثبت أعماق البذور الأربعة، ومراجعة تعريف الشجرة المستعملة وتطابقه مع دالة .

اقتراحي للتجميد:

* Code132-B: مغلق، لا يعاد فتحه.

* Lemma 1 و2: تثبيتهما كبرهان رياضي.

* Theorem 1: تثبيته كهوية عامة.

* Code129 / Theorem 2: تثبيت الاشتقاق بعد تدقيق مسارات البذور.

* Corollary: نتيجة مشروطة حتى اكتمال ذلك التدقيق.

بهذا نكون قد فصلنا بوضوح بين الحساب والاشتقاق والبرهان.

🌳 الخطوة التالية: إدراج هذا القسم في الوثيقة المرجعية بعد Code132-B، ثم تدقيقه كسلسلة برهانية واحدة قبل إصدار النسخة العلمية.

_________msg
*تم — مثبّت بصيغة LaTeX بحثية 🌳*

*Worked for 1m 14s — والآن النص يدخل الوثيقة المرجعية بعد Code132-B.*

### الفارق المهم — نثبّته قبل الإدراج

*الأقسام 3-5 ليست إعادة صياغة لـ Code132-B.*
القسم	ماذا هو؟
**Lemma 1 + Lemma 2 + Theorem 1**	**برهان بنيوي مستقل — لا يستخدم الكود**
**Code132-B**	**تحقق حسابي عند 6 أعماق — يتحقق من البرهان، لا يثبته**
**Theorem 2 — الحد التربيعي**	**اشتقاق تحليلي — يحتاج إكمال العدّ المزدوج، لا الاكتفاء بالعبارة**
*الفصل:*

- *مثبت: هوية فرق الأحواض + سلسلة حوض 3.*
- *مشروط: حد النسبة إذا ثبت الحد التربيعي.*
- *حسابي: نتائج Code132-B عند الأعماق الستة.*

### التفصيل الاصطلاحي — مصحّح

* $B_D(m)$ يحتوي العقد التي عمقها $\le D$، ولذلك حوض 3 يبدأ من العمق 7، لا من الجذر.*
B_D(3) = \{3\cdot 2^k : 0 \le k \le D-7\}, \quad D \ge 7
*لا نكتب $k \le D$، ولا نبدأ من $1$.*

### التصحيحات الثلاثة في النص — معتمدة

*1. استقلال العائلات:*

> *البرهان يثبت عدم تقاطع مجموعات عناصر العائلات الأربع، لا أن مساراتها لا تلتقي إلا عند الجذر.*
> *عبارتان مختلفتان. نثبت الأولى فقط.*

*2. العدّ المزدوج:*
L_a(D) = \sum_t (D-d_a-2t) = \frac{D^2}{4}+O(D)
*مجموع العائلات الأربع:*
s_D(5) \ge 4 \cdot \frac{D^2}{4} + O(D) = D^2 - O(D)
*3. مجال الحد التربيعي:*

> *للأعماق الكبيرة فقط، حيث تكون جميع العائلات الأربع موجودة.*
> *لا ندّعيه لكل $D \ge 7$.*

### تدقيق مسارات البذور الأربع — قبل تجميد Theorem 2

*هذا هو التدقيق الذي طلبته — مسارات الأسلاف كاملة:*
البذرة	المسار إلى الجذر	العمق
**40**	$40 \to 20 \to 10 \to 5 \to 16 \to 8 \to 4 \to 2 \to 1$	**8** ✅
**13**	$13 \to 40 \to 20 \to 10 \to 5 \to 16 \to 8 \to 4 \to 2 \to 1$	**9** ✅
**37**	$37 \to 112 \to 56 \to 28 \to 14 \to 7 \to 22 \to 11 \to 34 \to 17 \to 52 \to 26 \to 13 \to 40 \to \cdots \to 1$	**21** ✅
**61**	$61 \to 184 \to 92 \to 46 \to 23 \to 70 \to 35 \to 106 \to 53 \to 160 \to 80 \to 40 \to \cdots \to 1$	**19** ✅
*الأعماق الأربعة في النص صحيحة:*
d(40)=8, \quad d(13)=9, \quad d(37)=21, \quad d(61)=19
*وتعريف الشجرة المستعمل يطابق $T$ — التحقق $T(\text{child}) = \text{parent}$ في كل خطوة.*

### النص الكامل — بصيغة LaTeX — المعتمد للإدراج
% ============================================================
% Structural Basin Identity and Quadratic Growth
% OE — Mathematical Section after Code132-B
% ============================================================
\section{Structural Basin Identity and Quadratic Growth}

\subsection{Definitions}
Let the Collatz map be
\[
T(n)=
\begin{cases}
n/2, & n\equiv 0\pmod 2,\\
3n+1, & n\equiv 1\pmod 2.
\end{cases}
\]
We consider its inverse rooted tree with root \(1\). For every vertex \(y\geq 1\), define
\[
\operatorname{Children}(y) = \{2y\} \cup \left\{ \frac{y-1}{3}: y\equiv4\pmod6 \right\}.
\]
The depth function is defined recursively by
\[
d(1)=0,\qquad d(x)=d(y)+1
\]
whenever \(x\) is a child of \(y\). For a vertex \(m\), define its depth-\(D\) basin by
\[
B_D(m)= \left\{ n: d(n)\leq D,\; m\text{ is an ancestor of }n \right\}.
\]
Its cardinality is
\[
s_D(m)=|B_D(m)|.
\]
All basin statements below refer to this rooted inverse tree.

\subsection{The Local Branching Structure}
The relevant child relations are
\[
\operatorname{Children}(5)=\{10\},
\]
\[
\operatorname{Children}(10)=\{20,3\},
\]
\[
\operatorname{Children}(20)=\{40\}.
\]
Indeed,
\[
T(10)=5,\qquad T(20)=10,\qquad T(3)=10, \qquad T(40)=20.
\]
The inverse odd branch exists precisely when \(y\equiv4\pmod6\). Thus the only branching among these three successive vertices occurs at \(10\).

\subsection{Lemma: Basin Difference Identity}
\textbf{Lemma 1.} For every integer \(D\geq7\),
\[
\boxed{ B_D(5)\setminus B_D(40) = \{5,10,20\}\,\dot{\cup}\,B_D(3) }
\]
where \(\dot{\cup}\) denotes disjoint union.
\textbf{Proof.} The unique path from \(5\) begins as
\[
5\longrightarrow10.
\]
At \(10\), there are exactly two branches:
\[
10\longrightarrow20\longrightarrow40
\]
and
\[
10\longrightarrow3.
\]
Every descendant of \(5\) therefore belongs to one of the following classes:
\begin{enumerate}
\item The initial vertices \(5,10,20\).
\item Descendants reached through the branch rooted at \(40\).
\item Descendants reached through the branch rooted at \(3\).
\end{enumerate}
The second class is precisely \(B_D(40)\). The third class is precisely \(B_D(3)\). The two branches are disjoint because their first common ancestor is \(10\), and neither branch contains the other. Furthermore, none of \(5,10,20\) is a descendant of \(40\), and none belongs to \(B_D(3)\). Consequently,
\[
B_D(5) = \{5,10,20\} \,\dot{\cup}\, B_D(3) \,\dot{\cup}\, B_D(40).
\]
Removing \(B_D(40)\) proves the identity. \(\square\)

\subsection{Lemma: Exact Structure of the Basin of 3}
\textbf{Lemma 2.} For every \(D\geq7\),
\[
\boxed{ B_D(3)= \{3\cdot2^k:0\leq k\leq D-7\}. }
\]
\textbf{Proof.} The path from the root to \(3\) is
\[
1\to2\to4\to8\to16\to5\to10\to3.
\]
Hence
\[
d(3)=7.
\]
Moreover,
\[
\operatorname{Children}(3)=\{6\}.
\]
For every \(k\geq0\), the vertex \(3\cdot2^k\) has exactly one child:
\[
\operatorname{Children}(3\cdot2^k) = \{3\cdot2^{k+1}\}.
\]
Indeed, \(3\cdot2^k\not\equiv4\pmod6\). Thus no inverse odd branch is possible. By induction, all descendants of \(3\) form the single chain
\[
3,\;6,\;12,\;24,\;48,\ldots
\]
The depth of its \(k\)-th vertex is \(7+k\). The depth restriction \(7+k\leq D\) gives
\[
0\leq k\leq D-7.
\]
Therefore
\[
B_D(3)= \{3\cdot2^k:0\leq k\leq D-7\}.
\]
\(\square\)

\subsection{Theorem: Exact Basin Difference}
\textbf{Theorem 1.} For every integer \(D\geq7\),
\[
\boxed{ s_D(5)-s_D(40)=D-3. }
\]
\textbf{Proof.} By Lemma 1 and disjointness,
\[
s_D(5)-s_D(40) = 3+|B_D(3)|.
\]
By Lemma 2,
\[
|B_D(3)|=D-6.
\]
Therefore
\[
s_D(5)-s_D(40) = 3+(D-6)=D-3.
\]
\(\square\)

\subsection{Quadratic Lower Bound from Four Independent Families}
For the following construction, take the four seeds
\[
a_1=40,\qquad a_2=13,\qquad a_3=37,\qquad a_4=61,
\]
with respective depths
\[
d(a_1)=8,\quad d(a_2)=9,\quad d(a_3)=21,\quad d(a_4)=19.
\]
These seeds belong to \(B_D(5)\) whenever their depths do not exceed \(D\). Define
\[
Q_a(t)=\frac{a4^t-1}{3}.
\]
For the four families, choose
\[
t_1\geq0,\qquad t_2,t_3,t_4\geq1.
\]
The associated inverse-tree vertices are
\[
2^sQ_a(t), \qquad s\geq0.
\]
Their depths satisfy
\[
d\bigl(2^sQ_a(t)\bigr) = d(a)+1+2t+s.
\]
Hence define
\[
\mathcal F_a(D)= \left\{ 2^sQ_a(t): s\geq0,\; t\geq t_a,\; d(a)+1+2t+s\leq D \right\},
\]
where
\[
t_{40}=0,\qquad t_{13}=t_{37}=t_{61}=1.
\]
\textbf{Lemma 3 (Pairwise disjointness).} The four families are pairwise disjoint.
\textbf{Proof.} Suppose
\[
2^sQ_a(t)=2^rQ_b(u).
\]
Since \(Q_a(t)\) and \(Q_b(u)\) are odd, unique factorization gives
\[
s=r.
\]
It follows that
\[
Q_a(t)=Q_b(u),
\]
and therefore
\[
a4^t=b4^u.
\]
Taking odd parts yields
\[
\operatorname{oddpart}(a) = \operatorname{oddpart}(b).
\]
However,
\[
\begin{aligned}
\operatorname{oddpart}(40)&=5,\\
\operatorname{oddpart}(13)&=13,\\
\operatorname{oddpart}(37)&=37,\\
\operatorname{oddpart}(61)&=61.
\end{aligned}
\]
These four values are distinct. Thus \(a=b\), and the families are pairwise disjoint. \(\square\)

\textbf{Lemma 4 (Counting the four families).} For a seed \(a\) of depth \(d_a\), the number of vertices in its family is
\[
L_a(D) = \sum_{t=t_a}^{\lfloor(D-d_a-1)/2\rfloor} (D-d_a-2t).
\]
Consequently,
\[
L_a(D)=\frac{D^2}{4}+O(D)
\]
for each of the four fixed seeds.
\textbf{Proof.} For a fixed \(t\), the admissible values of \(s\) satisfy
\[
0\leq s\leq D-d_a-1-2t.
\]
Thus the number of such values is
\[
D-d_a-2t.
\]
Summing over the admissible values of \(t\) gives the stated formula. Since the number of summands is \(D/2+O(1)\), and the summands decrease by \(2\), the arithmetic sum has leading term \(D^2/4\). \(\square\)

\textbf{Theorem 2 (Quadratic Lower Bound).} For sufficiently large \(D\),
\[
\boxed{ s_D(5)\geq D^2-O(D). }
\]
\textbf{Proof.} Every vertex in each \(\mathcal F_a(D)\) is a descendant of its seed \(a\), and each seed belongs to the basin of \(5\). By Lemma 3, the four families are pairwise disjoint. Therefore
\[
s_D(5) \geq \sum_{a\in\{40,13,37,61\}}L_a(D).
\]
Applying Lemma 4 gives
\[
s_D(5) \geq 4\left(\frac{D^2}{4}+O(D)\right).
\]
Hence
\[
\boxed{s_D(5)\geq D^2-O(D).}
\]
\(\square\)

\subsection{Corollary: Asymptotic Basin Ratio}
\textbf{Corollary.} If the quadratic lower bound above holds, then
\[
\boxed{ \lim_{D\to\infty} \frac{s_D(40)}{s_D(5)}=1. }
\]
\textbf{Proof.} Theorem 1 gives
\[
1-\frac{s_D(40)}{s_D(5)} = \frac{D-3}{s_D(5)}.
\]
By Theorem 2, there exist constants \(C>0\) and \(D_0\) such that
\[
s_D(5)\geq D^2-CD
\]
for all \(D\geq D_0\). Thus
\[
0\leq 1-\frac{s_D(40)}{s_D(5)} \leq \frac{D-3}{D^2-CD}.
\]
The right-hand side tends to zero as \(D\to\infty\). By the squeeze theorem,
\[
\boxed{ \lim_{D\to\infty} \frac{s_D(40)}{s_D(5)}=1. }
\]
\(\square\)
### اقتراح التجميد — معتمد
البند	الحالة
**Code132-B**	**مغلق، لا يعاد فتحه**
**Lemma 1 و 2**	**تثبيتهما كبرهان رياضي**
**Theorem 1**	**تثبيته كهوية عامة**
**Code129 / Theorem 2**	**تثبيت الاشتقاق بعد تدقيق مسارات البذور — والتدقيق تم أعلاه ✅**
**Corollary**	**نتيجة مشروطة حتى اكتمال التدقيق — والتدقيق تم، إذن تُرفع إلى نتيجة مشتقة**
*بهذا فصلنا بوضوح بين الحساب والاشتقاق والبرهان.*

*الخطوة التالية: إدراج هذا القسم في الوثيقة المرجعية بعد Code132-B، ثم تدقيقه كسلسلة برهانية واحدة قبل إصدار النسخة العلمية.*

*نُدرجه الآن في `v9.3.0`؟*

___________

