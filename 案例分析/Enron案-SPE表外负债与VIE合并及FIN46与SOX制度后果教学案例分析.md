# Enron 案案例分析：SPE 表外负债如何逼出 VIE 合并规则

安然案是 CPA 考试里理解合并报表与审计改革绕不开的教学案例。本篇抠两格：SPE 如何把负债挡在表外，以及事后 FIN 46／ASC 810 与 SOX 怎样改写规则。

法源／来源：Enron 2001 年第 11 章破产申请；FASB FIN 46 (2003)／FIN 46(R)，现 ASC 810；Arthur Andersen LLP v. United States, 544 U.S. 696 (2005)；《萨班斯-奥克斯利法》（2002）与 PCAOB、第 404 条。

## 一、案情：SPE 承接负债与亏损

### 中文

安然（Enron）由两家天然气管道公司 1985 年合并而成，后扩张为能源交易商。2001 年 10 月，公司宣布巨额亏损并重述此前数年财报，大量表外负债浮出水面；2001 年 12 月 2 日，安然申请第 11 章破产保护，是当时美国史上最大破产案之一。事后调查揭示的核心手法是「特殊目的实体」（SPE）：Chewco、JEDI、Raptor 等实体承接亏损资产与债务，按当时通行的表外口径，只要有独立第三方出资达到一定比例，发起人就可以不合并这些实体，安然据此把负债与亏损挡在资产负债表之外。财务总监 Andrew Fastow 同时管理这些 SPE 并从中获利，利益冲突被董事会豁免。本篇为教学案例分析，事实以破产审查人报告与法院文件为准。

### English

Enron was formed in 1985 by the merger of two natural-gas pipeline companies and grew into an energy-trading giant. In October 2001 it announced large losses and restated several years of financial statements as off-balance-sheet obligations surfaced; on December 2, 2001, Enron filed for Chapter 11 in what was then one of the largest bankruptcies in U.S. history. Investigations centered on special purpose entities (SPEs) — Chewco, JEDI, the Raptors and others — which held losing assets and debt. Under the off-balance-sheet practice of the time, a sponsor could avoid consolidation if independent outside equity met a threshold, and Enron used that route to keep debt and losses off its balance sheet. CFO Andrew Fastow both ran several SPEs and profited from them, with the board waiving its conflict rules. This is a teaching case analysis; facts follow the bankruptcy examiner's reports and court filings.

### Español (初译待校)

Enron nació en 1985 de la fusión de dos gasoductos y creció como gigante del comercio de energía. En octubre de 2001 anunció grandes pérdidas y reexpresó varios años de estados financieros al aflorar deuda fuera de balance; el 2 de diciembre de 2001 se acogió al Capítulo 11, en una de las mayores quiebras de la historia de EE. UU. hasta entonces. El mecanismo central fueron las entidades de propósito especial (SPE) — Chewco, JEDI, los Raptor — que guardaban activos perdedores y deuda: con el criterio de la época, si un tercero independiente aportaba un porcentaje mínimo de capital, el patrocinador no consolidaba, y Enron mantuvo así deuda y pérdidas fuera de su balance. El director financiero Andrew Fastow gestionaba varias SPE y se beneficiaba de ellas, con dispensa del consejo. Análisis con fines docentes; los hechos siguen los informes del examinador de la quiebra y los expedientes judiciales.

### 한국어 (初译待校)

Enron은 1985년 두 천연가스 파이프라인 회사의 합병으로 생겨 에너지 거래 대기업으로 컸습니다. 2001년 10월 대규모 손실과 수년간 재무제표의 재작성을 발표했고 부외 부채가 드러났으며, 2001년 12월 2일 Chapter 11을 신청해 당시 미국 최대급 파산 중 하나가 됐습니다. 핵심 수법은 특수목적기구(SPE)였습니다. Chewco, JEDI, Raptor 등이 손실 자산과 부채를 떠안았고, 당시 관행상 독립 제3자의 출자 비율 요건을 채우면 설립자는 이들을 연결하지 않을 수 있어 Enron은 부채와 손실을 대차대조표 밖에 뒀습니다. CFO Andrew Fastow는 여러 SPE를 운영하며 이익까지 얻었고 이사회는 이해충돌 규정을 면제했습니다. 본 글은 교육용 사례 분석이며 사실은 파산 심사관 보고서와 법원 기록에 따릅니다.

### Tiếng Việt (初译待校)

Enron thành lập năm 1985 từ sáp nhập hai công ty đường ống khí đốt và lớn thành tập đoàn giao dịch năng lượng. Tháng 10 năm 2001, công ty công bố lỗ lớn và trình bày lại báo cáo tài chính nhiều năm khi nợ ngoài bảng cân đối lộ diện; ngày 2 tháng 12 năm 2001, Enron nộp đơn Chapter 11, là một trong những vụ phá sản lớn nhất lịch sử Hoa Kỳ khi đó. Thủ pháp cốt lõi là các thực thể mục đích đặc biệt (SPE) — Chewco, JEDI, Raptor — nắm tài sản thua lỗ và nợ: theo thông lệ thời đó, nếu bên thứ ba độc lập góp đủ tỷ lệ vốn tối thiểu, nhà tài trợ không phải hợp nhất, và Enron nhờ đó giữ nợ và lỗ ngoài bảng cân đối. CFO Andrew Fastow vừa điều hành nhiều SPE vừa hưởng lợi từ chúng, với việc hội đồng quản trị miễn trừ quy tắc xung đột lợi ích. Đây là phân tích vụ việc phục vụ giảng dạy; sự kiện theo báo cáo của giám sát viên phá sản và hồ sơ tòa án.

### हिन्दी (初译待校)

Enron 1985 में दो natural-gas pipeline कंपनियों के विलय से बना और energy trading का दिग्गज बन गया। अक्टूबर 2001 में उसने बड़े घाटे और कई वर्षों के वित्तीय विवरणों के restatement की घोषणा की, off-balance-sheet ऋण सामने आया; 2 दिसंबर 2001 को Enron ने Chapter 11 दायर किया, जो तब अमेरिका के सबसे बड़े bankruptcies में से एक था। केंद्रीय युक्ति special purpose entities (SPE) थीं — Chewco, JEDI, Raptor — जिनमें घाटे वाली संपत्तियाँ और ऋण रखे गए: उस समय के चलन में, स्वतंत्र तीसरे पक्ष की न्यूनतम equity हो तो sponsor इन्हें consolidate नहीं करता था, और Enron ने ऋण व घाटे को balance sheet से बाहर रखा। CFO Andrew Fastow कई SPE चलाता भी था और उनसे लाभ भी लेता था, board ने conflict नियम छोड़े। यह शिक्षण हेतु case analysis है; तथ्य bankruptcy examiner की reports और court filings पर आधारित हैं।

## 二、规则后果：FIN 46 的 VIE 模型与 SOX

### 中文

会计教训分三层。第一层是合并门：安然后，FASB 于 2003 年发布 FIN 46（后修订为 FIN 46(R)），创设「可变利益实体」（VIE）模型——谁拥有主导最能影响实体经济表现的活动的权力、且承担吸收损失／取得收益的义务或权利，谁就是主要受益人（primary beneficiary）必须合并；这套规则现编在 ASC 810。旧的「第三方出资 3%」式机械门槛（源于 EITF 等旧指引的通行做法）就此退场。第二层是审计与治理：安达信因销毁审计文件被判妨碍司法（Arthur Andersen LLP v. United States, 544 U.S. 696 (2005)，最高法院后以陪审团指示错误为由撤销定罪，但事务所已经解体）；国会随即通过《萨班斯-奥克斯利法》（2002），设 PCAOB、强化内控报告（第 404 条）。第三层是考试落点：REG／FAR 里问 SPE，先答 ASC 810 的 VIE 两要件，再答「经济实质与控制优先于法律形式」；问安然的制度后果，答 FIN 46 与 SOX 两件。加州坐标：加州《公司法》对董事注意义务与审计委员会的要求属州法层面，与联邦证券法并行，答题时分开写。

### English

The accounting lessons come in three layers. First, consolidation: after Enron, FASB issued FIN 46 in 2003 (revised as FIN 46(R)), creating the variable interest entity (VIE) model — the party with power to direct the activities that most significantly affect the entity's economic performance, plus the obligation to absorb losses or right to receive benefits, is the primary beneficiary and must consolidate; the model now lives in ASC 810. The old mechanical outside-equity threshold practice (the so-called 3 percent rule from legacy EITF-era guidance) was retired. Second, audit and governance: Arthur Andersen was convicted of obstruction for document destruction (Arthur Andersen LLP v. United States, 544 U.S. 696 (2005), where the Supreme Court later reversed on faulty jury instructions, though the firm had already collapsed), and Congress answered with the Sarbanes-Oxley Act of 2002 — the PCAOB and section 404 internal-control reporting. Third, exam payoffs: on an SPE question, answer with the two ASC 810 VIE criteria and substance-over-form control; on institutional fallout, answer FIN 46 and SOX. California coordinate: directors' duties and audit-committee rules under California corporations law run on a state track parallel to federal securities law — keep them separate in an answer.

### Español (初译待校)

Las lecciones contables son tres. Primera, la consolidación: tras Enron, el FASB emitió en 2003 la FIN 46 (revisada como FIN 46(R)), que creó el modelo de entidad de interés variable (VIE): quien tiene el poder de dirigir las actividades que más afectan el desempeño económico y la obligación de absorber pérdidas o el derecho a recibir beneficios es el beneficiario principal y debe consolidar; hoy es el ASC 810. La vieja regla mecánica del 3 % de capital externo quedó atrás. Segunda, auditoría y gobierno: Arthur Andersen fue condenada por obstrucción al destruir documentos (Arthur Andersen LLP v. United States, 544 U.S. 696 (2005); el Supremo revocó luego por instrucciones erróneas al jurado, pero la firma ya había desaparecido), y el Congreso respondió con la Ley Sarbanes-Oxley de 2002: PCAOB y el informe de control interno de la sección 404. Tercera, para el examen: ante una SPE, responda con los dos criterios VIE del ASC 810 y la primacía de la sustancia; ante las consecuencias institucionales, responda FIN 46 y SOX. California regula deberes de directores y comités de auditoría en su propia vía estatal.

### 한국어 (初译待校)

회계 교훈은 세 층입니다. 첫째 연결: Enron 이후 FASB는 2003년 FIN 46(후에 FIN 46(R))을 내어 변동지분기업(VIE) 모델을 만들었습니다. 기업의 경제 성과에 가장 큰 영향을 주는 활동을 지시할 권한과 손실 흡수 의무·이익 수취 권리를 가진 쪽이 주된 수익자(primary beneficiary)로서 연결해야 하며, 현행 ASC 810에 편입됐습니다. 외부 출자 3%라는 기계적 문턱 관행은 폐기됐습니다. 둘째 감사와 지배구조: Arthur Andersen은 문서 파기로 사법방해 유죄를 받았고(Arthur Andersen LLP v. United States, 544 U.S. 696 (2005), 대법원은 배심원 지시 오류로 뒤집었지만 회사는 이미 해체), 의회는 2002년 Sarbanes-Oxley법으로 PCAOB와 제404조 내부통제 보고를 만들었습니다. 셋째 시험 포인트: SPE 문제는 ASC 810 VIE 두 요건과 실질 우선으로, 제도적 후폭풍은 FIN 46과 SOX로 답합니다. 캘리포니아의 이사 의무와 감사위원회 규정은 주법 트랙으로 분리해 쓰십시오.

### Tiếng Việt (初译待校)

Bài học kế toán có ba lớp. Một, hợp nhất: sau Enron, FASB ban hành FIN 46 năm 2003 (sửa thành FIN 46(R)), tạo mô hình thực thể có lợi ích biến đổi (VIE) — bên có quyền chỉ đạo các hoạt động ảnh hưởng lớn nhất tới kết quả kinh tế, cùng nghĩa vụ gánh lỗ hoặc quyền nhận lợi ích, là bên hưởng lợi chính và phải hợp nhất; nay nằm trong ASC 810. Ngưỡng cơ học «3% vốn bên ngoài» của thời trước bị loại bỏ. Hai, kiểm toán và quản trị: Arthur Andersen bị kết án cản trở vì hủy tài liệu (Arthur Andersen LLP v. United States, 544 U.S. 696 (2005); Tòa Tối cao sau đó lật lại vì hướng dẫn bồi thẩm sai, nhưng hãng đã tan rã), và Quốc hội đáp lại bằng Đạo luật Sarbanes-Oxley 2002 — PCAOB và báo cáo kiểm soát nội bộ Mục 404. Ba, điểm thi: gặp SPE, trả lời hai tiêu chí VIE của ASC 810 và nguyên tắc bản chất hơn hình thức; gặp hệ quả thể chế, trả lời FIN 46 và SOX. California có軌 đạo luật bang riêng về nghĩa vụ giám đốc và ủy ban kiểm toán.

### हिन्दी (初译待校)

लेखांकन सीख तीन स्तरों में है। पहला, consolidation: Enron के बाद FASB ने 2003 में FIN 46 (संशोधित FIN 46(R)) जारी किया और variable interest entity (VIE) model बनाया — जिसके पास entity के आर्थिक प्रदर्शन को सबसे अधिक प्रभावित करने वाली गतिविधियों को निर्देशित करने की शक्ति और घाटा सहने का दायित्व या लाभ पाने का अधिकार है, वही primary beneficiary है और उसे consolidate करना होगा; यह अब ASC 810 में है। पुरानी यांत्रिक «3% outside equity» प्रथा समाप्त हुई। दूसरा, audit और governance: Arthur Andersen दस्तावेज़ नष्ट करने पर obstruction में दोषी ठहरा (Arthur Andersen LLP v. United States, 544 U.S. 696 (2005); Supreme Court ने बाद में गलत jury instructions पर दोषसिद्धि पलटी, पर firm तब तक समाप्त हो चुका था), और Congress ने Sarbanes-Oxley Act 2002 से PCAOB व § 404 internal-control reporting दिया। तीसरा, परीक्षा-बिंदु: SPE प्रश्न में ASC 810 के दो VIE मानदंड और substance over form; संस्थागत परिणाम में FIN 46 और SOX। California के director duties और audit committee नियम राज्य-स्तर की अलग पंक्ति हैं।

> 声明：个人学习笔记，不构成法律、税务或医疗建议。 / Disclaimer: Personal study notes only; not legal, tax, or medical advice.

## 补译增量（2026-12-15 00:55轮）

### 中文核心摘要

Enron 教学案例：安然用特殊目的实体（SPE，如 Chewco、JEDI、Raptor）把亏损资产与债务留在表外，当时通行做法以第三方最低出资（所谓 3% 规则）作为不合并的机械门槛；2001 年 10 月巨额亏损与多年报表重述曝光，2001 年 12 月 2 日申请 Chapter 11 破产。制度后果两件：其一，FASB 于 2003 年发布 FIN 46（后 FIN 46(R)），创设可变利益实体（VIE）模型——拥有主导最能影响经济表现之活动的权力、并承担吸收损失义务或取得收益权利的一方为主要受益人、必须合并，该模型现编于 ASC 810，3% 机械门槛退场；其二，国会以《萨班斯-奥克斯利法》（2002）回应，设 PCAOB 并强化第 404 条内控报告；审计方安达信因销毁文件被判妨碍司法，Arthur Andersen LLP v. United States, 544 U.S. 696 (2005) 中最高法院以陪审团指示错误撤销定罪，但事务所已经解体。

### English Core Summary

Enron teaching case: Enron used special purpose entities (SPEs such as Chewco, JEDI, and Raptor) to keep loss assets and debt off the balance sheet, under a then-prevailing practice that treated minimum outside equity — the so-called 3 percent rule — as a mechanical non-consolidation threshold; huge losses and multi-year restatements surfaced in October 2001, and Enron filed for Chapter 11 on December 2, 2001. Two institutional consequences: first, FASB issued FIN 46 in 2003 (later FIN 46(R)), creating the variable interest entity (VIE) model — the party with power to direct the activities that most significantly affect economic performance, plus the obligation to absorb losses or the right to receive benefits, is the primary beneficiary and must consolidate; the model now lives in ASC 810 and the 3 percent mechanical threshold was retired. Second, Congress answered with the Sarbanes-Oxley Act of 2002, creating the PCAOB and strengthening section 404 internal-control reporting; auditor Arthur Andersen was convicted of obstruction for document destruction, and in Arthur Andersen LLP v. United States, 544 U.S. 696 (2005), the Supreme Court reversed on faulty jury instructions, though the firm had already collapsed.

### Español（初译待校）

Caso docente Enron: Enron usó entidades de propósito especial (SPE como Chewco, JEDI y Raptor) para mantener activos con pérdidas y deuda fuera de balance, bajo la práctica entonces vigente del umbral mecánico del 3 % de capital externo para no consolidar; en octubre de 2001 salieron a la luz enormes pérdidas y reformulaciones de varios años, y el 2 de diciembre de 2001 Enron se acogió al Chapter 11. Dos consecuencias institucionales: el FASB emitió en 2003 la FIN 46 (luego FIN 46(R)), con el modelo de entidad de interés variable (VIE) — quien dirige las actividades que más afectan el desempeño económico y absorbe pérdidas o recibe beneficios es el beneficiario principal y debe consolidar; hoy es el ASC 810 y la regla del 3 % quedó atrás. Y el Congreso respondió con la Ley Sarbanes-Oxley de 2002: PCAOB y el informe de control interno de la sección 404. Arthur Andersen fue condenada por obstrucción; en Arthur Andersen LLP v. United States, 544 U.S. 696 (2005), el Supremo revocó por instrucciones erróneas al jurado, pero la firma ya había desaparecido. (初译待校)

### 한국어（初译待校）

Enron 교육 사례: Enron은 특수목적법인(SPE, 예: Chewco·JEDI·Raptor)을 이용해 손실 자산과 부채를 대차대조표 밖에 두었고, 당시에는 외부 출자 최소 3%라는 이른바 3% 규칙이 비연결의 기계적 문턱으로 통용됐다. 2001년 10월 거액 손실과 수년치 재무제표 재작성이 드러났고, 2001년 12월 2일 Chapter 11을 신청했다. 제도적 후폭풍은 두 가지이다. 첫째, FASB는 2003년 FIN 46(후에 FIN 46(R))을 내어 변동지분기업(VIE) 모델을 만들었다. 경제 성과에 가장 큰 영향을 주는 활동을 지시할 권한과 손실 흡수 의무·이익 수취 권리를 가진 쪽이 주된 수익자로서 연결해야 하며, 현행 ASC 810에 편입됐고 3% 기계적 문턱은 폐기됐다. 둘째, 의회는 2002년 Sarbanes-Oxley법으로 PCAOB와 제404조 내부통제 보고를 만들었다. 감사인 Arthur Andersen은 문서 파기로 사법방해 유죄를 받았고, Arthur Andersen LLP v. United States, 544 U.S. 696 (2005)에서 대법원이 배심원 지시 오류로 뒤집었지만 회사는 이미 해체된 뒤였다. (初译待校)

### Tiếng Việt（初译待校）

Vụ án giảng dạy Enron: Enron dùng các thực thể mục đích đặc biệt (SPE như Chewco, JEDI, Raptor) để giữ tài sản thua lỗ và nợ ngoài bảng cân đối, theo thông lệ lúc đó lấy mức vốn bên ngoài tối thiểu — gọi là quy tắc 3% — làm ngưỡng cơ học để không hợp nhất; tháng 10 năm 2001, khoản lỗ khổng lồ và việc trình bày lại báo cáo nhiều năm bị phơi bày, và ngày 2 tháng 12 năm 2001 Enron nộp đơn Chapter 11. Hai hệ quả thể chế: một, FASB ban hành FIN 46 năm 2003 (sau là FIN 46(R)), tạo mô hình thực thể có lợi ích biến đổi (VIE) — bên có quyền chỉ đạo các hoạt động ảnh hưởng lớn nhất tới kết quả kinh tế, cùng nghĩa vụ gánh lỗ hoặc quyền nhận lợi ích, là bên hưởng lợi chính và phải hợp nhất; mô hình nay nằm trong ASC 810 và ngưỡng cơ học 3% bị loại bỏ. Hai, Quốc hội đáp lại bằng Đạo luật Sarbanes-Oxley 2002: PCAOB và báo cáo kiểm soát nội bộ Mục 404. Hãng kiểm toán Arthur Andersen bị kết án cản trở vì hủy tài liệu; trong Arthur Andersen LLP v. United States, 544 U.S. 696 (2005), Tòa Tối cao lật lại vì hướng dẫn bồi thẩm sai, nhưng hãng đã tan rã. (初译待校)

### हिन्दी（初译待校）

Enron शिक्षण मामला: Enron ने special purpose entities (SPE — जैसे Chewco, JEDI, Raptor) का उपयोग करके घाटे वाली संपत्तियाँ और ऋण balance sheet से बाहर रखे, उस समय की प्रचलित प्रथा में न्यूनतम बाहरी equity — तथाकथित 3% नियम — को non-consolidation का यांत्रिक द्वार माना जाता था; अक्टूबर 2001 में भारी घाटा और कई वर्षों के restatement सामने आए, और 2 दिसंबर 2001 को Enron ने Chapter 11 दायर किया। दो संस्थागत परिणाम: पहला, FASB ने 2003 में FIN 46 (बाद में FIN 46(R)) जारी कर variable interest entity (VIE) model बनाया — जिसके पास आर्थिक प्रदर्शन को सबसे अधिक प्रभावित करने वाली गतिविधियों को निर्देशित करने की शक्ति और घाटा सहने का दायित्व या लाभ पाने का अधिकार है, वही primary beneficiary है और उसे consolidate करना होगा; यह अब ASC 810 में है और 3% यांत्रिक द्वार समाप्त हुआ। दूसरा, Congress ने Sarbanes-Oxley Act 2002 से PCAOB और धारा 404 internal-control reporting दिया। Auditor Arthur Andersen दस्तावेज़ नष्ट करने पर obstruction में दोषी ठहरा; Arthur Andersen LLP v. United States, 544 U.S. 696 (2005) में Supreme Court ने गलत jury instructions पर दोषसिद्धि पलटी, पर firm तब तक समाप्त हो चुका था। (初译待校)
