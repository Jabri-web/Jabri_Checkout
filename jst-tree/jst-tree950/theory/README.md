
## The Mirror-Tree Structural Framework | إطار الشجرة المرآة

**Version:** v9.5.1 — What a tree v1.0.0
**الإصدار:** v9.5.1 — ما هي الشجرة v1.0.0
**Date:** 8 December 2026 | **التاريخ:** 8 ديسمبر 2026م

> **Golden Rule / القاعدة الذهبية:**
> Computation is one thing, interpretation is another, proof is a third.
> الحساب شيء، والتفسير شيء، والبرهان شيء ثالث.

---

## Approved Author Data | بيانات المؤلف المعتمدة

| Field / البند | Approved Value / القيمة المعتمدة |
|---|---|
| Full name / الاسم الكامل | Eng. Abdulla Mohammed Nasser Al-Jabri |
| Name in headers / الاسم في الترويسات | Eng. Abdulla Al-Jabri |
| Role / الدور | Independent Researcher / باحث مستقل |
| Place / المكان | Sana'a - Republic of Yemen / صنعاء - الجمهورية اليمنية |
| ORCID | 0009-0003-3319-3822 |
| Email / البريد | jabri62018@gmail.com |
| Website / الموقع | https://jabri-com.vercel.app/ |
| Reference file / الملف المرجعي | jabri-v930-ar.tex — OE v9.3.0 — Frozen draft, 4 December 2026 |
| v9.2.0 record / سجل v9.2.0 | DOI 10.5281/zenodo.24833659 |
| v9.3.0 record / سجل v9.3.0 | DOI 10.5281/zenodo.24843146 |

**Distribution rule / قاعدة التوزيع:**
Full name in records and documentation, short name in headers only.
الاسم الكامل في السجل والتوثيق، والاسم المختصر في الترويسات فقط.
No other name form is used in this repository.
لا تُستخدم أي صيغة اسم أخرى في هذا المستودع.

---

## What is JST? | ما هي JST؟

**English:**
JST — Jabri Structural Theory — The Mirror-Tree Structural Framework.
A number is not a single value alone, but a node within a system of relations.
Every forward transition has a conditional inverse image, and from the succession of these relations the tree structure is formed,
while proving basin completeness remains an independent question.

Your image +1 and your shadow −1 — two faces of one process: you go and return.

**العربي:**
JST — نظرية الجبري البنيوية — إطار الشجرة المرآة.
العدد ليس قيمة منفردة وحدها، بل عقدة داخل منظومة علاقات.
كل انتقال أمامي له صورة عكسية مشروطة، ومن تتابع هذه العلاقات تتكون بنية الشجرة،
بينما يبقى إثبات اكتمال الحوض سؤالاً مستقلاً.

صورتك +1 وظلك −1 — وجهان لعملية واحدة: تذهب وتعود.

---

## Files in this repository | ملفات هذا المستودع

| File / الملف | Description / الوصف |
|---|---|
| `what-tree.tex` | English version — What a tree / النسخة الإنجليزية — ما هي الشجرة |
| `what-tree-ar.tex` | Arabic version — What a tree / النسخة العربية — ما هي الشجرة |
| `what-proof.tex` | JST Proof + Appendix A — v9.5.0 + JST-43.1 / البرهان + الملحق A |
| `jst-committee-package.tex` | Submission File for the Committee / ملف التقديم للجنة |
| `jabri-tree.png` | Figure 0 — First hand drawing / الشكل 0 — الرسم اليدوي الأول |
| `Jabri-tree2.png` | Figure 1 — Second drawing / الشكل 1 — الرسم الثاني |
| `README.md` | This file / هذا الملف |

**Important / مهم:**
- File names are case-sensitive.
- أسماء الملفات حساسة لحالة الأحرف.
- `Jabri-tree2.png` starts with capital `J`, not `jabri-tree2.png`.
- `Jabri-tree2.png` تبدأ بحرف `J` كبير، وليست `jabri-tree2.png`.
- Both images must be in the same folder as the `.tex` files.
- الصورتان يجب أن تكونا في نفس مجلد ملفات `.tex`.

### How to compile / طريقة الترجمة

```bash
# English / الإنجليزي
pdflatex what-tree.tex
pdflatex what-proof.tex
pdflatex jst-committee-package.tex

# Arabic / العربي — needs XeLaTeX
xelatex what-tree-ar.tex
---

## General Framework | الإطار العام

### The Transformation — Uncompressed Only | التحويل — غير المضغوط فقط
T(n) = n/2    if n is even / إذا كان n زوجياً
T(n) = 3n+1   if n is odd / إذا كان n فردياً
*Methodological note / ملاحظة منهجية:*
The compressed OE transformation is another definition, and its laws are different.
We do not transfer any result from here to OE without independent verification.
التحويل المضغوط OE تعريف آخر، وقوانينه مختلفة.
لا ننقل أي نتيجة من هنا إلى OE دون تحقق مستقل.

### The Six Terms | المصطلحات الستة
Term / المصطلح	Structural Definition / التعريف البنيوي
Ancestor / السلف	The node from which we reach another node according to the direction of the tree
Successor / الخلف	The node resulting from applying the relation
Pair / الزوج	Two nodes linked by a defined relation
Child / الولد	A valid inverse ancestor of the node
Node / العقدة	A numerical element with a position and relations in the graph
Basin / الحوض	The set of nodes that reach a common root
*A node =* a bundle of lines, not a point.
*العقدة =* حزمة خطوط، وليست نقطة.
*A line =* a crossing position where the branching degree changes.
*الخط =* موضع عبور تتغير عنده درجة التفرع.
*A horizontal line =* cuts that lie in the same level and have the same pattern of change.
*الخط الأفقي =* قطوع تقع في نفس المستوى ولها نفس نمط التغير.

### Journey Numbers — A Map, Not a Proof | أرقام الرحلة — خريطة، وليست برهاناً
Number / العدد	Structural Meaning / المعنى البنيوي
360	The total frame — your complete cycle / الإطار الكلي — دورتك الكاملة
22.5	The structural angle — the tilt of the gaze / الزاوية البنيوية — ميل النظرة
21	The composition — 16 + 5 — the Center + the Seed / التكوين — 16 + 5 — المركز + البذرة
16	The Center — 2⁴ — Stability / المركز — 2⁴ — الثبات
5	The Seed — 4 + 1 — The new beginning / البذرة — 4 + 1 — البداية الجديدة
3	The odd relation — 3x+1 — The transformation / العلاقة الفردية — 3x+1 — التحويل
1	The Root — The origin and the reference / الجذر — الأصل والمرجع
360 ÷ 22.5 = 16
16 + 5 = 21
4 + 1 = 5
The computation is correct — but the structural interpretation is the theory, not the computation.
الحساب صحيح — لكن التفسير البنيوي هو النظرية، وليس الحساب.

### The Journey — From S to S' | الرحلة — من S إلى S'
Journey / الرحلة	Path / المسار
S	Root ← Stem ← Branches ← Crown (Mirror) / الجذر ← الجذع ← الفروع ← التاج (المرآة)
S'	Mirror (DNA) ← Branches ← Stem ← Root / المرآة (DNA) ← الفروع ← الجذع ← الجذر
- Your front face: your image +1 — generates the successor.
- وجهك الأمامي: صورتك +1 — يولد الخلف.
- Your back face: your shadow -1 — recovers the ancestor.
- وجهك الخلفي: ظلك −1 — يستعيد السلف.

---

## Predecessors, Cut, and Levels | الأسلاف والقطع والمستويات

### Full Predecessors / الأسلاف الكاملة
P_full(n) = { 2n } ∪ { (n-1)/3 }   if n ≡ 4 (mod 6)
P_full(n) = { 2n }                 otherwise
### The Cut — To Break the Representation Cycle Only | القطع — لكسر دورة التمثيل فقط
P_cut(n) = P_full(n) \ {1}   if n = 4
P_cut(n) = P_full(n)         if n ≠ 4
### Levels / المستويات
L_0 = {1}
L_{d+1} = ( ⋃_{u ∈ L_d} P_cut(u) ) \ ⋃_{j=0}^{d} L_j
𝒯_cut = ⋃_{d≥0} L_d
*Important distinction / تمييز مهم:*
The forward function T has not changed. T(1) = 4 is still true.
الدالة الأمامية T لم تتغير. T(1) = 4 ما زالت صحيحة.
The cut is a modification in the structural graph representation (deleting the inverse edge 4 → 1 to break the cycle),
and the forward path ends at 1 and never needs the step 1 → 4.
القطع تعديل في تمثيل الرسم البنيوي (حذف الحافة العكسية 4 → 1 لكسر الدورة)،
والمسار الأمامي ينتهي عند 1 ولا يحتاج أبداً خطوة 1 → 4.

---

## JST Lemma 1 — The Mirror Identity | معكوسية المرآة

*Status / الحالة:* PROVED — on the controlled domain / مُثبت — على المجال المضبوط
f(x) = 3x + 1        where x is a positive odd integer
Y = { y ∈ 2ℕ : y ≡ 1 (mod 3), y ≥ 4 }
g(y) = (y - 1) / 3
Claim: g(f(x)) = x , f(g(y)) = y
Proof: g(f(x)) = (3x+1-1)/3 = x
       f(g(y)) = 3·((y-1)/3)+1 = y
*Why does domain control matter? / لماذا يهم ضبط المجال؟*
Because f does not take any even number, but only Y,
and g is not defined on any number, but only on Y where the result is odd.
Without this control, the identity is incomplete.
لأن f لا تأخذ أي عدد زوجي، بل Y فقط،
و g غير معرّفة على أي عدد، بل على Y فقط حيث الناتج فردي.
دون هذا الضبط، تكون الهوية ناقصة.

*What the identity does not prove / ما لا تثبته الهوية:*
It does not prove that every number reaches the root.
لا تثبت أن كل عدد يصل إلى الجذر.

---

## The Four Theorems — M1 to M4 | النظريات الأربع — M1 إلى M4

### Theorem 1 — Predecessor Characterisation (M1) — PROVED
### النظرية 1 — توصيف الأسلاف (M1) — مُثبتة
|P_full(n)| = 2  ⟺  n ≡ 4 (mod 6) , otherwise 1
*Proof / البرهان:*
The even predecessor 2n always exists.
The odd predecessor (n−1)/3 exists only if n−1 ≡ 0 (mod 3) and (n−1)/3 is odd, i.e. n ≡ 4 (mod 6).
السلف الزوجي 2n موجود دائماً.
السلف الفردي (n−1)/3 موجود فقط إذا كان n−1 ≡ 0 (mod 3) وكان (n−1)/3 فردياً، أي n ≡ 4 (mod 6).

### Theorem 2 — Branching Bound (M2) — PROVED
### النظرية 2 — حد التفرع (M2) — مُثبتة
|L_d| ≤ 2^d    ∀ d ≥ 0
*Proof by induction / بالاستقراء:*
Each node has at most two predecessors, so |L_{d+1}| ≤ 2|L_d|.
لكل عقدة سلفان على الأكثر، إذن |L_{d+1}| ≤ 2|L_d|.

### Theorem 3 — Level Monotonicity (M3) — SUSPENDED in this package
### النظرية 3 — رتابة المستويات (M3) — معلقة في هذه الحزمة
|L_{d+1}| ≥ |L_d|
*Committee decision / قرار اللجنة:*
Keep M3 SUSPENDED until the logical dependence order is completed:
definition of h ← M4 ← φ ← injectivity ← M3.
تبقى M3 معلقة حتى يكتمل ترتيب الاعتماد المنطقي:
تعريف h ← M4 ← φ ← الأحادية ← M3.

*Proof from M4 (recorded in http://what-proof.tex Appendix A):*
From M4: n ∈ L_d iff h(n) = d.
Since T(2u) = u, then h(2u) = h(u) + 1 = d+1, so 2u ∈ L_{d+1}.
The map φ(u) = 2u is injective.
Therefore |L_{d+1}| ≥ |L_d|.

*Approved order / الترتيب المعتمد:*
1. Define h as first-arrival time. / عرّف h كزمن الوصول الأول.
2. Prove M4. / أثبت M4.
3. Prove that φ(u) = 2u really lies in L_{d+1}, using h(2u) = h(u) + 1. / أثبت أن φ(u) = 2u تقع فعلاً في L_{d+1}.
4. Prove injectivity. / أثبت الأحادية.
5. Conclude M3. / استنتج M3.

> In `what-proof.tex` Appendix A (v9.5.0 + JST-43.1), M3 is recorded as PROVED from M4 and Exact Coverage.
> في `what-proof.tex` الملحق A (v9.5.0 + JST-43.1)، تُسجَّل M3 على أنها مُثبتة من M4 والتغطية الدقيقة.
> The two records are not merged. This README keeps the committee package status: SUSPENDED.
> السجلان لا يُدمجان. هذا الريدمي يحفظ حالة حزمة اللجنة: معلقة.

### Theorem 4 — Height Equals Depth (M4) — PROVED on the Basin
### النظرية 4 — الارتفاع يساوي العمق (M4) — مُثبتة على الحوض
h(v) = d    ∀ v ∈ L_d
B_1 = { n ∈ ℕ⁺ : ∃ k ≥ 0 , T^k(n) = 1 }
h: B_1 → ℕ_0 ,  h(n) = min{ k ≥ 0 : T^k(n) = 1 }
n ∈ L_d  ⟺  h(n) = d
*Proof by structural induction / بالاستقراء البنيوي:*
v ∈ L_{d+1} has parent u ∈ L_d by construction,
and h(u) = d by the induction hypothesis, and if v reached 1 in fewer than d+1 steps
then u would reach it in fewer than d — a contradiction.

*Note / ملاحظة:*
M4 is proved on the basin 𝒯_cut only, not on all ℕ⁺.
M4 مُثبتة على الحوض 𝒯_cut فقط، وليست على كل ℕ⁺.

---

## JST Lemma 2 — Exact Coverage — PROVED
## JST Lemma 2 — التغطية الدقيقة — مُثبت

For every n ∈ ℕ⁺, if h(n) < ∞ (i.e. n reaches 1), then:
1. The first-arrival path n → T(n) → … → 1 exactly reverses the P_cut edges.
2. n ∈ L_d ⟺ h(n) = d.

*Result / النتيجة:*
⋃_{d≥0} L_d = B_1   — a structural result on the arrival basin (PROVED)
⋃_{d≥0} L_d = ℕ⁺   — the open claim linked to the Collatz conjecture (OPEN)
*Important correction / تصحيح مهم:*
The cut inverse path may not use the edge 1 → 4, but it may pass through the number 4,
like the inverse path 1 → 2 → 4 → 8, because the path stops at the first arrival at 1.
المسار العكسي المقطوع لا يجوز أن يستخدم الحافة 1 → 4، لكنه قد يمر بالعدد 4،
مثل المسار العكسي 1 → 2 → 4 → 8، لأن المسار يتوقف عند الوصول الأول إلى 1.

*What the lemma does not prove / ما لا يثبته الليما:*
It does not prove that every positive integer belongs to the basin.
لا يثبت أن كل عدد صحيح موجب ينتمي إلى الحوض.

---

## The Separation Theorem — PROVED as an Equivalence
## نظرية الفصل — مُثبتة كتكافؤ
𝒯_cut = ℕ⁺  ⟺  ∀ n ∈ ℕ⁺ ∃ k≥0 : T^k(n) = 1
⟺  ∃ h: ℕ⁺ → ℕ such that T^{h(n)}(n) = 1  ∀ n ∈ ℕ⁺
An equivalence theorem, it does not prove either side.
It only proves that the three sides are equivalent, and that proving any one of them proves the rest.
نظرية تكافؤ، لا تثبت أي طرف.
تثبت فقط أن الأطراف الثلاثة متكافئة، وأن إثبات أي واحد منها يثبت الباقي.

---

## The Big Discovery — Horizontal Comparison | الاكتشاف الكبير — المقارنة الأفقية

*Status / الحالة:* EXPLORATORY by Committee Decision | استكشافي بقرار اللجنة

Everything that was done vertically: 16 → 5 → 10 → 20
كل ما تم عمودياً: 16 → 5 → 10 → 20
Horizontal comparison: Compare the node with the one beside it on the same line, not with the one above it.
المقارنة الأفقية: قارن العقدة مع التي بجانبها على نفس الخط، لا مع التي فوقها.

- *One line:* 10 is the daughter of 5, and 64 is the daughter of 32 — two parallel measures.
  10 has two branches: 20 and 3.
  64 has two branches: 128 and 21.
  Both branched — but with completely different numbers.
- *Sisters from the same mother:* The two daughters of 10 are 20 and 3.
  20 has one branch: 40.
  3 has one branch: 6.
  The mother branched, and the two daughters did not branch.

*Branching is not* a trait the mother passes to her daughters.
*التفرع ليس* صفة تورثها الأم لبناتها.
*Branching is* a trait of the line itself — a trait of the position.
*التفرع* صفة الخط نفسه — صفة الموضع.

- Vertical comparison says: How is the node generated? / المقارنة العمودية تقول: كيف تولدت العقدة؟
- Horizontal comparison says: Why did this node branch and its neighbour not branch? / المقارنة الأفقية تقول: لماذا تفرعت هذه العقدة ولم تتفرع جارتها؟
- And both together show us the law. / وكلاهما معاً يرياننا القانون.

---

## Cut and Hub — JST-4B to JST-7 | القطع والمحور — JST-4B إلى JST-7

*Cut Rule / قاعدة القطع:*
CUT on edge u → v   ⟺   t(u) ≠ t(v)
t(v) = Leaf    if d(v) = 0
t(v) = Path    if d(v) = 1
t(v) = Branch  if d(v) ≥ 2
*Three definitions of degree / ثلاثة تعريفات للدرجة:*
Definition / التعريف	Cuts on the sample (18 edges) / القطوع على العينة (18 حافة)
d_direct — number of direct children	11
d_branch — 0 if d < 2	8
d_typed — −1 leaf / 1 path / ≥2 branching	11
d_typed is more informative because it preserves the distinction between leaf, path, and branching.
And the symbol −1 is a conventional classification for the leaf, not a negative branching degree.
d_typed أكثر إفادة لأنه يحفظ التمييز بين الورقة والمسار والتفرع.
والرمز −1 تصنيف اصطلاحي للورقة، وليس درجة تفرع سالبة.

*Cut is* a property of the edge, and *hub is* a property of the node:
*القطع* صفة الحافة، و*المحور* صفة العقدة:
C(v) = C_in(v) + C_out(v)
- 10 is a branching hub: It receives one cut (5 → 10), and it emits two cuts (10 → 20, 10 → 3).
- 10 محور تفرع: يستقبل قطعاً واحداً (5 → 10)، ويصدر قطعين (10 → 20، 10 → 3).
- 21 is a merging hub on the corrected graph: It receives one cut (64 → 21), and it emits one cut (21 → 42).
- 21 محور دمج على الرسم المصحح: يستقبل قطعاً واحداً (64 → 21)، ويصدر قطعاً واحداً (21 → 42).
- Correction: P_full(32) = {64}, P_full(64) = {128, 21}, so the edge 32 → 21 does not exist in the graph defined by these predecessors.
- تصحيح: P_full(32) = {64}، P_full(64) = {128, 21}، إذن الحافة 32 → 21 غير موجودة في الرسم المعرف بهذه الأسلاف.

*Hub vector / متجه المحور:*
H(v) = ( C_in , C_out , deg⁻(v) , deg⁺(v) )
*Hub classification / تصنيف المحور:*
Ordinary Path Node — Branch Hub — Merge Hub — Mixed Hub — Leaf.
عقدة مسار عادية — محور تفرع — محور دمج — محور مختلط — ورقة.

*Note / ملاحظة:*
On the raw graph, 21 receives two edges and is classified as a Merge Hub.
After the JST-12 correction (deleting 32 → 21), the cut counts must be recalculated on the corrected graph.
On the corrected graph, the classification of 21 is recalculated from the single edge 64 → 21.
على الرسم الخام، تستقبل 21 حافتين وتُصنف محور دمج.
بعد تصحيح JST-12 (حذف 32 → 21)، يجب إعادة حساب القطوع على الرسم المصحح.
على الرسم المصحح، يُعاد حساب تصنيف 21 من الحافة الواحدة 64 → 21.

---

## The Physical Model — A Proposal, Not a Proof
## النموذج الفيزيائي — مقترح، وليس برهاناً

*Classification / التصنيف:* THEORETICAL — testable, not tested / نظري — قابل للاختبار، غير مختبر

An optical branching network: Each node = a beam splitter with one or two outputs.
The second output exists if and only if n ≡ 4 (mod 6) holds.
شبكة بصرية متفرعة: كل عقدة = مقسم شعاع بمخرج أو مخرجين.
المخرج الثاني موجود إذا وفقط إذا تحقق n ≡ 4 (mod 6).

*The corrected equation / المعادلة المصححة:*
Q(d) = N_0 · η^d
A beam splitter does not double the number of photons, so the total depends only on transfer efficiency, not on |L_d|.
And the old equation Q(d) = N_0 · |L_d| · η^d is rejected in the stated model.
مقسم الشعاع لا يضاعف عدد الفوتونات، لذا يعتمد المجموع على كفاءة النقل فقط، لا على |L_d|.
والمعادلة القديمة Q(d) = N_0 · |L_d| · η^d مرفوضة في النموذج المعلن.

*What the model tests / ما يختبره النموذج:*
Conservation of photon number, and the number of effective outputs = |L_d|.
حفظ عدد الفوتونات، وعدد المخارج الفعالة = |L_d|.

*What it does not test / ما لا يختبره:*
Monotonicity, nor completeness, nor Collatz.
لا الرتابة، ولا الاكتمال، ولا كولاتز.

*What must not be claimed / ما يجب ألا يُدعى:*
Conserved energy, increasing entropy, quantum energy levels, a physical proof of Collatz.
The correct title: A proposed model — not a "complete physical proof".
طاقة محفوظة، إنتروبيا متزايدة، مستويات طاقة كمية، برهان فيزيائي على كولاتز.
العنوان الصحيح: نموذج مقترح — وليس "برهان فيزيائي كامل".

---

## General Note — The Meaning of PASS | ملاحظة عامة — معنى PASS

PASS results in codes mean passing the defined tests within the stated execution scope, and do not stand as a substitute for independent mathematical proofs.
نتائج PASS في الأكواد تعني اجتياز الاختبارات المعرفة ضمن نطاق التنفيذ المعلن، ولا تقوم مقام البراهين الرياضية المستقلة.

And the title "closing the proof" must not be used for JST-26 in a way that suggests proving Collatz;
the correct title is: "M1/M2/M3 tests and numerical re-verification".
وعنوان "إغلاق البرهان" يجب ألا يُستخدم لـ JST-26 بما يوحي بإثبات كولاتز؛
العنوان الصحيح هو: "اختبارات M1/M2/M3 وإعادة التحقق العددية".

---

## JST-43.1 — Universal Dyadic Depth Law
## JST-43.1 — قانون العمق الثنائي العام

*Executive number:* JST-43.1 | *Research stage:* JST-28-B2.9
*Status:* PROVED for the corrected formulas below — FROZEN in http://jst-50rproduct-v950.py
*Judgment:* JST-43 in its original form is not to be frozen — its L2 is wider than its proof. JST-43.1 in this form is PROVED.
*الحكم:* JST-43 بصيغتها الأصلية لا تُجمد — L2 فيها أوسع من برهانها. JST-43.1 بهذه الصيغة مُثبتة.

### Definitions — No Proof Without Definitions | تعريفات — لا برهان دون تعريفات

*Definition 1 — Basin / الحوض.*
B(r) = { n ∈ ℕ⁺ : ∃ j ≥ 0 , T^j(n) = r }
That is: the set of all numbers whose forward path reaches r at some time.
أي: مجموعة كل الأعداد التي يصل مسارها الأمامي إلى r في وقت ما.

*Definition 2 — First-arrival time / زمن الوصول الأول.*
For every v ∈ B(r):
τ_r(v) = min { j ≥ 0 : T^j(v) = r }
If v ∉ B(r) then τ_r(v) is undefined. Everything that follows is conditioned on v ∈ B(r).
إذا كان v ∉ B(r) فإن τ_r(v) غير معرّف. كل ما يأتي مشروط بـ v ∈ B(r).

*Definition 3 — Basin depth / عمق الحوض.*
h(r) = sup { τ_r(n) : n ∈ B(r) }
With the convention: if the set is unbounded above, then h(r) = ∞.
بالاصطلاح: إذا كانت المجموعة غير محدودة من الأعلى، فإن h(r) = ∞.

### Theorem 0 — Deterministic Division — PROVED
### النظرية 0 — القسمة الحتمية — مُثبتة

*Claim / الادعاء:*
For every v ≥ 1 and every k ≥ 0:
T^k(2^k v) = v
T^j(2^k v) = 2^{k-j} v   for 0 ≤ j ≤ k
*Proof / البرهان:*
By induction on j. Base j=0: T^0(2^k v) = 2^k v. Step: Assume the formula holds at j where 0 ≤ j < k. Then T^j(2^k v) = 2^{k-j} v. And because j < k, then k-j ≥ 1, so the number 2^{k-j} v is even. Therefore the next step of T is division by 2: T^{j+1}(2^k v) = T(2^{k-j} v) = 2^{k-j-1} v. At j=k we obtain T^k(2^k v) = v.

*Conclusion / الخلاصة:*
The first k steps of the path of 2^k v are deterministic division, there is no branch in them and no choice. The path does not branch here. This is the cornerstone of everything that follows.
الخطوات الأولى k من مسار 2^k v قسمة حتمية، لا تفرع فيها ولا اختيار. المسار لا يتفرع هنا. هذا حجر الأساس لكل ما يأتي.

### Theorem 1 — Universal Basin Depth Theorem — PROVED
### النظرية 1 — نظرية عمق الحوض العام — مُثبتة

*Claim / الادعاء:*
h(r) = ∞   ∀ r ∈ ℕ⁺
*Proof / البرهان:*
Fix r. Look at the family: n_k = 2^k r, k = 0, 1, 2, ...
Step 1 — The whole family is in the basin. From Theorem 0 with v = r: T^k(n_k) = T^k(2^k r) = r. Therefore n_k ∈ B(r) for every k.
Step 2 — The first-arrival time equals k exactly. We claim: τ_r(n_k) = k. First, k suffices: T^k(n_k) = r, so τ_r(n_k) ≤ k. Second, no earlier arrival: Let 0 ≤ j < k. From Theorem 0: T^j(n_k) = 2^{k-j} r. And because k-j ≥ 1, then 2^{k-j} r ≠ r (because the factor 2^{k-j} > 1). Therefore T^j(n_k) ≠ r for every j < k. So the first j that satisfies T^j(n_k) = r is j = k exactly.
Step 3 — Taking the supremum. { τ_r(n) : n ∈ B(r) } ⊇ { 0, 1, 2, 3, ... } Because τ_r(n_k) = k for every k. The set is unbounded above, so h(r) = ∞. And this for every r, without any assumption about Collatz.

*What we proved and what we did not prove / ما أثبتناه وما لم نثبته:*
- We proved: Every basin contains an infinite family with depths going to infinity.
- أثبتنا: كل حوض يحتوي عائلة لانهائية بأعماق تذهب إلى اللانهاية.
- We did not prove: That every number belongs to basin 1. This is Collatz itself, and it is open.
- لم نثبت: أن كل عدد ينتمي إلى الحوض 1. هذا هو كولاتز نفسه، وهو مفتوح.
- We did not prove: A closed formula for τ_r(v) for an arbitrary v without computing its path.
- لم نثبت: صيغة مغلقة لـ τ_r(v) لعدد v اعتباطي دون حساب مساره.

### Why the General Formula ∀ r Is Wrong — FALSE
### لماذا الصيغة العامة ∀ r خاطئة — FALSE

The formula:
τ_r(2^k v) = k + τ_r(v)   ∀ r, v
Is wrong. One counterexample is enough:
الصيغة خاطئة. مثال مضاد واحد يكفي:

- r = 2, v = 1, k = 1
- τ_2(1) = 2 because 1 → 4 → 2
- The formula claims: τ_2(2) = 1 + 2 = 3
- But the truth is: τ_2(2) = 0 because 2 = r itself
- 0 ≠ 3

Second example / مثال ثان:
- r = 4, v = 1, k = 2
- τ_4(1) = 1, τ_4(4) = 0 ≠ 2 + 1

The reason: τ is the first arrival, not the last arrival. The path of 2^k v may pass through r during the first divisions, before it reaches v. In the example: 2^1 · 1 = 2 = r, so arrival happened at step 0, not after k + m.
السبب: τ هو الوصول الأول، وليس الوصول الأخير. مسار 2^k v قد يمر بـ r أثناء القسمات الأولى، قبل أن يصل إلى v. في المثال: 2^1 · 1 = 2 = r، إذن الوصول حدث عند الخطوة 0، وليس بعد k + m.

### Theorem 2 — Odd-Root Dyadic Shift Theorem — PROVED
### النظرية 2 — نظرية الإزاحة الثنائية للجذر الفردي — مُثبتة

*Assumption / الافتراض:* r is odd, and v ∈ B(r). / r فردي، و v ∈ B(r).

*Claim / الادعاء:*
τ_r(2^k v) = k + τ_r(v)   ∀ k ≥ 0
*Proof / البرهان:*
Let m = τ_r(v). We prove the equality by two inequalities.
First — τ_r(2^k v) ≤ k + m. From Theorem 0: T^k(2^k v) = v. Then T^m(v) = r by definition of m. Therefore T^{k+m}(2^k v) = r. So the first-arrival time is less than or equal to k+m.
Second — No earlier arrival than k+m. We need: T^j(2^k v) ≠ r for every j < k+m. We divide into two cases.
Case 1 — j < k. From Theorem 0: T^j(2^k v) = 2^{k-j} v. And because k-j ≥ 1, the number is even. But r is odd by assumption. Therefore T^j(2^k v) ≠ r. This is the heart of the proof: The first divisions are all even, and the odd root cannot equal them.
Case 2 — k ≤ j < k+m. Write j = k + t where 0 ≤ t < m. Then: T^j(2^k v) = T^t(T^k(2^k v)) = T^t(v). And by definition of m = τ_r(v) as first arrival from v, we have T^t(v) ≠ r for every t < m. Therefore T^j(2^k v) ≠ r.
Combining the two cases: No arrival before k+m. With the first inequality: τ_r(2^k v) = k + m = k + τ_r(v).

*Special result — the Collatz case / نتيجة خاصة — حالة كولاتز:*
Because r = 1 is odd, the law holds for every v ∈ B(1):
τ_1(2^k v) = k + τ_1(v)
And this is the case we really need in JST. The generalisation to ∀ r was the error, not the case r=1.
وهذه هي الحالة التي نحتاجها فعلاً في JST. التعميم إلى ∀ r كان الخطأ، وليست حالة r=1.

### Theorem 3 — The General Formula for Even Root — PROVED
### النظرية 3 — الصيغة العامة للجذر الزوجي — مُثبتة

*Assumption / الافتراض:* v ∈ B(r), k ≥ 0, without assuming that r is odd. / دون افتراض أن r فردي.

*Claim / الادعاء:*
τ_r(2^k v) = min( k + τ_r(v) , { k-a : r = 2^a v , 1 ≤ a ≤ k } )
With the convention: If there is no a satisfying r = 2^a v, then the second term is absent, and τ = k + τ_r(v) remains.
بالاصطلاح: إذا لم يوجد a يحقق r = 2^a v، فإن الحد الثاني غائب، ويبقى τ = k + τ_r(v).

*Equivalent formula — The Exception Classification / صيغة مكافئة — تصنيف الاستثناء:*
τ_r(2^k v) ≠ k + τ_r(v)  ⟺  ∃ a ∈ {1, ..., k} : r = 2^a v
That is, the shift law fails exactly when the root is one of the nodes lying in the initial division chain. And this is a necessary and sufficient criterion.
أي: قانون الإزاحة يفشل بالضبط عندما يكون الجذر واحداً من العقد الواقعة في سلسلة القسمة الابتدائية. وهذا معيار ضروري وكافٍ.

*Note / ملاحظة:*
a — if it exists — is unique, because r/v is a specific power of 2.
a — إن وجد — وحيد، لأن r/v قوة محددة من 2.

*Proof / البرهان:*
Let m = τ_r(v).
Case A — There is no a satisfying r = 2^a v. We repeat the proof of Theorem 2, but Case 1 needs modification: If j < k, then T^j(2^k v) = 2^{k-j} v. If it equalled r, we would have r = 2^a v with a = k-j, 1 ≤ a ≤ k, which is excluded by assumption. Therefore no arrival before k. And Case 2 as before: No arrival in [k, k+m) by definition of m. Therefore τ = k + m.
Case B — There is a satisfying r = 2^a v, 1 ≤ a ≤ k. Then at step j_0 = k - a: T^{j_0}(2^k v) = 2^{k-j_0} v = 2^a v = r. So arrival happened at k-a. And we prove it is the first: If j < k-a, then T^j(2^k v) = 2^{k-j} v with k-j > a, so it does not equal 2^a v = r. And if k-a < j < k+m, then either j < k so T^j = 2^{k-j} v ≠ r by the same argument, or j ≥ k so j is after the first arrival anyway. Therefore the first arrival is k-a. And it is smaller than k+m, because a ≥ 1 and m ≥ 0. Therefore the min picks k-a, which is correct.

*Why is Theorem 2 a special case of Theorem 3? / لماذا النظرية 2 حالة خاصة من النظرية 3؟*
If r is odd, there cannot be a ≥ 1 with r = 2^a v, because 2^a v is even. Therefore the second term in the general formula is always absent, and the formula becomes τ_r(2^k v) = k + τ_r(v). And this is exactly Theorem 2. Theorem 2 is the odd special case of Theorem 3. This unifies the two results in one framework.
إذا كان r فردياً، لا يمكن أن يوجد a ≥ 1 مع r = 2^a v، لأن 2^a v زوجي. إذن الحد الثاني في الصيغة العامة غائب دائماً، وتصبح الصيغة τ_r(2^k v) = k + τ_r(v). وهذه هي النظرية 2 بالضبط. النظرية 2 هي الحالة الفردية الخاصة من النظرية 3. هذا يوحد النتيجتين في إطار واحد.

*Unified form of Theorem 2 (case k=1) / الصيغة الموحدة للنظرية 2 (حالة k=1):*
τ_r(2v) = 0                if r = 2v
τ_r(2v) = 1 + τ_r(v)       if r ≠ 2v , v ∈ B(r) , v odd
The reason: The first branch because τ_r(x) = 0 ⟺ x = r. The second branch because r ≠ 2v, and the first arrival does not occur at time zero, so the arrival time equals one step plus the arrival time from v.
السبب: الفرع الأول لأن τ_r(x) = 0 ⟺ x = r. الفرع الثاني لأن r ≠ 2v، والوصول الأول لا يحدث عند الزمن صفر، إذن زمن الوصول يساوي خطوة واحدة زائد زمن الوصول من v.

*Verification examples / أمثلة تحقق:*
Example / المثال	Old formula / الصيغة القديمة	Corrected formula / الصيغة المصححة	Truth / الحقيقة
r=2, v=1, k=1	3	min(3,0)=0	0 ✅
r=4, v=1, k=2	3	min(3,0)=0	0 ✅
r=4, v=2, k=1	3	min(3,0)=0	0 ✅
r=1, v=3, k=2	9	9 — no a	9 ✅
(12 → 6 → 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1 in 9)

### Independent Numerical Verification — JST-43.1 | تحقق عددي مستقل — JST-43.1

- Helper: Correct for all tested v,k.
- Theorem 1: τ_r(2^k·r) = k for all tested r up to k=9.
- Theorem 2 (odd root): Correct for all (r,v,k) where v is in the basin.
- Theorem 3 (general formula): 493 triples (r,v,k), 0 mismatches.

*Documentation note / ملاحظة توثيق:*
exceptions=2 appeared in the test sample, not one — two cases satisfy r = 2^a v in the sample. This is not a contradiction, but a property of the sample. The theorem itself is sound.
ظهر exceptions=2 في عينة الاختبار، لا واحد — حالتان تحققان r = 2^a v في العينة. هذا ليس تناقضاً، بل خاصية في العينة. النظرية نفسها سليمة.

This is numerical verification, it does not replace the analytic proof above.
هذا تحقق عددي، لا يحل محل البرهان التحليلي أعلاه.

*Documentation / توثيق:*
210 reproduced in the independent JST-43 code (30×7=210) — 493 recorded in an independent experiment — do not merge.
210 أُعيد إنتاجها في كود JST-43 المستقل (30×7=210) — 493 مسجلة في تجربة مستقلة — لا تدمج.

### Fixing audit_full — Passing root | إصلاح audit_full — تمرير الجذر

The fix in JST-43-L3 is sound, with one correction that must enter JST-43.1:
The old function assumed root 1, although build_layers allows changing the root.
الإصلاح في JST-43-L3 سليم، مع تصحيح واحد يجب أن يدخل JST-43.1:
الدالة القديمة افترضت الجذر 1، مع أن build_layers يسمح بتغيير الجذر.

*Correct formula / الصيغة الصحيحة:*
def audit_full_fixed(nodes, edges, layers, root=1):
    node_set = set(nodes)
    seen = set()
    overlap = []
    for d, L in enumerate(layers):
        inter = seen & set(L)
        if inter:
            overlap.append((d, sorted(inter)[:5]))
        seen |= set(L)
    disjoint = not overlap
    union_ok = seen == node_set
    children = defaultdict(list)
    for u, v in edges:
        children[u].append(v)
    reached = {root} if root in node_set else set()
    q = deque(reached)
    while q:
        u = q.popleft()
        for w in children.get(u, []):
            if w not in reached:
                reached.add(w)
                q.append(w)
    connected = reached == node_set
    # The rest of the cycle, edge, and layer checks remain as in the previous version.
That is: Pass root to the checker, do not fix it to 1. This does not change any previous numerical result, because they were all root=1, but it prevents a future error when testing other basins.
أي: مرر الجذر إلى المدقق، لا تثبته على 1. هذا لا يغير أي نتيجة عددية سابقة، لأنها كلها كانت الجذر=1، لكنه يمنع خطأ مستقبلياً عند اختبار أحواض أخرى.

---

## New — JST v9.5.0 (JST-41 to JST-50) | جديد — JST v9.5.0 (JST-41 إلى JST-50)

- The computational audit of JST-43.1–JST-50 is reproducible within the documented domains. Each mathematical claim retains its own proof status.
- التدقيق الحسابي لـ JST-43.1–JST-50 قابل لإعادة الإنتاج ضمن المجالات الموثقة. كل ادعاء رياضي يحتفظ بحالة برهانه الخاصة.
- Three-state search: HIT / CYCLE / UNKNOWN — and UNKNOWN never turns into a negation.
- بحث ثلاثي الحالات: HIT / CYCLE / UNKNOWN — و UNKNOWN لا يتحول أبداً إلى نفي.
- Two implementation corrections: not_confirmed_sample instead of missing_sample, and checking both sides in the disjointness branch.
- تصحيحان تنفيذيان: not_confirmed_sample بدل missing_sample، وفحص الطرفين في فرع عدم التداخل.
- Corrected ∅ formulation: In ordinary mathematics ∅ ≠ 0 and |∅| = 0; and von Neumann 0 := ∅ is a notation, not a conceptual identity.
- صيغة ∅ المصححة: في الرياضيات العادية ∅ ≠ 0 و |∅| = 0؛ و von Neumann 0 := ∅ ترميز، وليس هوية مفاهيمية.
- Framed equivalence: B(r1) ∩ B(r2) ≠ ∅ ⟺ r1 ∈ B(r2) ∨ r2 ∈ B(r1).
- تكافؤ مؤطر: B(r1) ∩ B(r2) ≠ ∅ ⟺ r1 ∈ B(r2) ∨ r2 ∈ B(r1).

*Verification notebook / دفتر التحقق:*
https://colab.research.google.com/drive/1n_1ATQaZtE1TlEXPjGQQfOKU4lEw_lps

---

## What Is Proved, and What Remains Open — Final Table
## ما هو المُثبت، وما يبقى مفتوحاً — الجدول النهائي
Claim / الادعاء	Status / الحالة
Definition of P_full / تعريف P_full	PROVED / مُثبت
Deleting edge 4 → 1 / حذف الحافة 4 → 1	PROVED / مُثبت
M1 — Predecessor Characterisation / توصيف الأسلاف	PROVED / مُثبت
M2 — Branching Bound / حد التفرع	PROVED / مُثبت
M3 — Level Monotonicity / رتابة المستويات	SUSPENDED in committee package / PROVED from M4 and Exact Coverage in what-proof Appendix A — معلقة في حزمة اللجنة / مُثبتة من M4 والتغطية الدقيقة في ملحق البرهان A
M4 — h(v) = d on the Basin / الارتفاع = العمق على الحوض	PROVED on the Basin / مُثبت على الحوض
JST Lemma 1 — Mirror Identity / معكوسية المرآة	PROVED on the Controlled Domain / مُثبت على المجال المضبوط
JST Lemma 2 — Exact Coverage / التغطية الدقيقة	PROVED / مُثبت
Separation Theorem / نظرية الفصل	PROVED as an Equivalence / مُثبت كتكافؤ
Cut and Hub (JST-4B to JST-7) / القطع والمحور	Structural audit on a sample / تدقيق بنيوي على عينة
Physical Model / النموذج الفيزيائي	THEORETICAL / نظري
JST-43.1 — Theorem 0 — Deterministic Division / القسمة الحتمية	PROVED / مُثبت
JST-43.1 — Theorem 1 — h(r) = ∞ ∀ r / عمق الحوض لانهائي	PROVED / مُثبت
JST-43.1 — Theorem 2 — τ_r(2^k v) = k + τ_r(v) for odd r / الإزاحة للجذر الفردي	PROVED / مُثبت
JST-43.1 — Theorem 3 — General min Formula / الصيغة العامة min	PROVED / مُثبت
JST-43.1 — Necessary and Sufficient Exception Criterion / معيار الاستثناء الضروري والكافي	PROVED / مُثبت
τ_r(2^k v) = k + τ_r(v) for ∀ r / الإزاحة لكل r	FALSE — rejected by counterexample / خاطئة — مرفوضة بمثال مضاد
JST-45 — Dyadic Membership Transfer / نقل العضوية الثنائي	PROVED / مُثبت
JST-46 — General Ancestor Transfer / نقل السلف العام	PROVED / مُثبت