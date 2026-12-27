# LAB 39 — مختبر هندسة أجهزة أشباه الموصلات وVLSI | Semiconductor Devices & VLSI Engineering Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ14 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and a 14-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-semiconductor-vlsi/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-semiconductor-vlsi
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## الوحدات | Modules

1. **مادة وتطعيم سيليكون** — Vt=kT/q، مستوى فيرمي EF−Ei=Vt·ln(N/ni) لنوع n وEi−EF لنوع p (بولتزمان غير متدهور، تحذير قرب حافة النطاق)، مقاومية ρ=1/(qNμ) وموصلية بحركية مدخلة، أقلية ni²/N، طول ديباي، انتشار أينشتاين D=μVt وطول انتشار √(Dτ). ni يُدخل مباشرة (افتراضي 1.0×10¹⁰ cm⁻³ عند 300K تقريب موسوم) مع ni(T) تقريبي موسوم للمقارنة فقط.
2. **وصلة PN وثنائي** — Vbi=Vt·ln(NaNd/ni²)، عرض استنزاف فجائي W وامتداداه Wp/Wn بجهد انحياز Va (Va≥Vbi مرفوض لانهيار التقريب)، Emax=2(Vbi−Va)/W، سعة Cj=εA/W، تيار I=Is[exp(Va/(nVt))−1] بحارس فيض، مقاومة ديناميكية rd=nVt/[Is·exp(Va/(nVt))] (→ ∞ عملياً عند تلاشي الأسّي underflow في الانحياز العكسي العميق)، قدرة.
3. **BJT** — Ic=Is·exp(Vbe/Vt)(1+Vce/VA) بحارس فيض، gm=Ic/Vt، rπ=β/gm، ro=(VA+Vce)/Ic، كسب −gm(Rc‖RL‖ro)، وfT≈gm/[2π(Cπ+Cμ)] تقريب موسوم بسعات مدخلة.
4. **MOSFET** — Cox=εox/tox، وkn=(μnCox/2)(W/L) بتعريف موثق، كشف منطقة قطع/خطية/تشبع وID بمعادلتي القانون التربيعي مع λ، gm وro في التشبع، أثر جسم Vth=Vth0+γ(√(2φF+Vsb)−√(2φF))، ميل تحت عتبة S=n·Vt·ln10 موسوم.
5. **عاكس CMOS ومنطق** — VM بحل عددي تنصيف لمعادلتي التشبع، VOH/VOL مثاليان، هوامش ضوضاء مبسّطة موسومة بوضوح (NML≈VM−VOL، NMH≈VOH−VM — ليست VIH/VIL)، تأخير tp≈CL·Vdd/(2Idsat) موسوم (اختيار موثق بدل 0.69ReqCL)، قدرة ديناميكية αCLVdd²f وتسرب Vdd·Ileak، PDP≈Pdyn·tp وEDP=PDP·tp موسومان ويعتمدان على α·f ويصفران عند α·f=0 (ليسا طاقة التبديل الجوهرية CL·Vdd²).
6. **توصيلات وقياس وعائد** — مقاومة سلك R=ρL/(W·T)، سعة c′L بسعة مدخلة، تأخير Elmore موزع 0.5RC موسوم، عدد مكررات أمثل تقريبي موسوم √[RC/(2R0C0)]، عائد بواسون exp(−D0A) ومورفي [(1−exp(−D0A))/(D0A)]²، شرائح/رقاقة تقريب موسوم، قياس Dennard مثالي موسوم بعامل κ.
7. **CSV I–V ثنائي صارم** — ترويسة دقيقة `voltage_V,current_A` فقط، ≥5 صفوف بجهود متمايزة (التكرار مرفوض وموثق)، رفض اقتباس/أعمدة زائدة/فراغات/غير منتهية، ملاءمة ln(I) مقابل V للنقاط I>0 لاستخراج n وIs وR² وRMSE وبقايا. العيّنة الافتراضية اصطناعية موسومة مولّدة من معادلة الثنائي، مع رفع ملف ومسح وجدول ورسم.

تصدير CSV/JSON من لوحة التحكم: مدخلات ونتائج ونقاط CSV مع وحدة لكل قيمة، مصدر بيانات موسوم (مدخلات مستخدم قد تشمل قيم بداية تعليمية غير معدّلة/عيّنة اصطناعية)، حدود نماذج، علم صحة لكل قسم ومدخل، أرقام سالبة تبقى رقمية والفواصل/الاقتباس آمنة مع تحييد حقن الصيغ للنصوص (بما فيه تجاوز المسافات/التاب والأحرف صفرية العرض U+200B). رفع CSV فاشل (>1MB/قراءة) لا يمسح البيانات السابقة المعروضة/المصدّرة. القيم الظاهرة عند فتح الصفحة قيم بداية تعليمية. رسم canvas حي لكل وحدة من الوحدات السبع.

**Modules (English):** 1) Silicon material & doping (Fermi level, resistivity at entered mobility, Debye length, Einstein diffusion; ni entered directly with labelled ni(T) comparison). 2) PN junction & diode (Vbi, depletion width rejecting Va≥Vbi, Emax, Cj, guarded diode current, rd). 3) BJT (Early-effect Ic, gm, rπ, ro, gain, labelled fT). 4) MOSFET (Cox, documented kn definition, region detection, square-law ID with λ, body effect, labelled subthreshold slope). 5) CMOS inverter (VM by bisection, labelled simplified noise margins, labelled tp delay, dynamic/leakage power, PDP≈Pdyn·tp / EDP=PDP·tp depending on α·f and zero when α·f=0, not the intrinsic CL·Vdd² switching energy). 6) Interconnect/scaling/yield (wire R, labelled Elmore delay and repeater estimate, Poisson/Murphy yield, labelled dies/wafer and ideal Dennard scaling). 7) Strict diode I–V CSV ln(I) fit extracting n and Is.

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة — لوحة التحكم والعيّنة الاصطناعية الموسومة تعمل فوراً. / Open the preview — dashboard and labelled synthetic sample work immediately.
2. غيّر أي مدخل في الأقسام السبعة؛ المؤشرات الأربعة عشر والرسوم السبعة تتحدث فوراً، والمدخل غير الصالح يظهر خطأً ثنائي اللغة وقيمة «—» دون انهيار ودون بقاء قيم قديمة. / Change any input in the seven sections; the 14 indicators and seven charts update instantly, invalid input shows a bilingual error and “—” with no crash and no stale values.
3. الصق CSV بالصيغة المعلنة أو ارفع ملفاً (يبقى على جهازك) لاستخراج n وIs من بيانات ثنائيك، أو امسحه أو أعد العيّنة الموسومة. / Paste CSV in the declared format or upload a file (stays on your device) to extract n and Is from your diode data, clear it, or reload the labelled sample.
4. صدّر النتائج CSV/JSON من اللوحة، بدّل اللغة من الأعلى، واسأل صابونة AI (الكرة الحمراء) عن أي قسم — أسئلة المختبر تُجاب محلياً من بياناتك الحية والأسئلة العامة تُرسل لخدمتها. / Export CSV/JSON, switch language, and ask Sabouna AI (red ball) about any section — lab questions are answered locally from your live data, general questions go to her service.

## حدود النموذج | Model limits

نماذج تحليلية مبسّطة موسومة صراحة وحدودها موثقة داخل كل قسم — **تعليمي فقط: ليس تصميم شرائح/VLSI للإنتاج، ولا تصنيعاً، ولا تأهيل عملية، ولا مطابقة أي كود أو قاعدة تصميم.** بولتزمان غير متدهور وتأيّن كامل؛ وصلة فجائية بتقريب استنزاف بلا انهيار عكسي؛ BJT مبسّط وfT موسوم؛ MOSFET قانون تربيعي قناة طويلة بلا تشبع سرعة/DIBL؛ هوامش ضوضاء CMOS مبسّطة موسومة وتأخير موسوم؛ Elmore/مكررات/Dennard موسومة؛ عائد بعيوب عشوائية منتظمة.

Labelled simplified analytical models with limits documented in each section — **educational only: not production chip/VLSI design, not fabrication, not process qualification, and not code/design-rule compliance.** Non-degenerate Boltzmann with complete ionisation; abrupt junction depletion approximation without reverse breakdown; simplified BJT with labelled fT; long-channel square-law MOSFET without velocity saturation/DIBL; labelled simplified CMOS noise margins and delay; labelled Elmore/repeaters/Dennard; yield under random uniform defects.

المراجع في `docs/REFERENCES.md` (Sze & Ng، Sedra/Smith، Weste & Harris، Pierret).

## التواصل | Contact

Instagram: [@hd34](https://instagram.com/hd34) · Phone/WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — رخصة MIT، انظر `LICENSE`.
