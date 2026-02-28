# قسم النتائج والتحليل
## Results and Analysis Section

---

## 1. نظرة عامة على البيانات
### 1.1 Overview of Data

بعد تطبيق مرحلة المعالجة المسبقة للبيانات (Data Preprocessing)، تم تحليل **114,239 سجل** يمثلون السجلات الأكاديمية للطلاب. بلغت نسبة النجاح الإجمالية **80.0%** من إجمالي السجلات.

After applying the data preprocessing stage, **114,239 records** representing student academic records were analyzed. The overall success rate reached **80.0%** of total records.

![توزيع حالات النجاح والرسوب](./pass_fail_distribution.png)

---

## 2. نتائج تطبيق خوارزمية Apriori قبل التجميع
## 2. Results of Apriori Algorithm Application Before Clustering

تم تطبيق خوارزمية Apriori على كامل البيانات دون تقسيمها إلى Clusters، باستخدام معايير:
- **الدعم الأدنى (Minimum Support)**: 0.05
- **الثقة الأدنى (Minimum Confidence)**: 0.6

نتج عن التحليل استخراج **30 قاعدة ارتباط** قوية. فيما يلي أبرز **3 قواعد** تم اختيارها بناءً على أعلى نسب الثقة (Confidence):

The Apriori algorithm was applied to the entire dataset without clustering, using the following criteria:
- **Minimum Support**: 0.05
- **Minimum Confidence**: 0.6

The analysis resulted in extracting **30 strong association rules**. Below are the top **3 rules** selected based on highest confidence values:

### 2.1 القاعدة الأولى (Rule 1)

**السوابق (Antecedents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الدراسي = نظام عادي (School system = regular)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)
- شريحة سنة التسجيل ≥ 2015 (Registration bucket ≥ 2015)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0503 (5.03%)
- **الثقة (Confidence)**: 0.9531 (95.31%)
- **الرفع (Lift)**: 7.16
- **الرافعة (Leverage)**: 0.0433
- **الاقتناع (Conviction)**: 18.47

**التفسير:** تشير هذه القاعدة إلى أن الطلاب الراسبين في النظام العادي والثانوية العامة، والذين حصلوا على نسبة نجاح أقل من 70% في الثانوية، يظهرون علاقة قوية جداً (ثقة 95.31%) مع كونهم من مواليد 1996 فما بعد، ومسجلين بعد عام 2015، وعلامة النجاح لديهم "ر".

**Interpretation:** This rule indicates that failing students in regular and high school systems with high school success rates below 70% show a very strong relationship (95.31% confidence) with being born in 1996 or later, registered after 2015, and having a success sign of "ر".

---

### 2.2 القاعدة الثانية (Rule 2)

**السوابق (Antecedents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الدراسي = نظام عادي (School system = regular)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0503 (5.03%)
- **الثقة (Confidence)**: 0.9531 (95.31%)
- **الرفع (Lift)**: 7.16
- **الرافعة (Leverage)**: 0.0433
- **الاقتناع (Conviction)**: 18.46

**التفسير:** هذه القاعدة مشابهة للقاعدة الأولى ولكن تركز على العلاقة بين الطلاب الراسبين وكونهم من مواليد 1996 فما بعد، مع علامة النجاح "ر".

**Interpretation:** This rule is similar to Rule 1 but focuses on the relationship between failing students and being born in 1996 or later, with a success sign of "ر".

---

### 2.3 القاعدة الثالثة (Rule 3)

**السوابق (Antecedents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الدراسي = نظام عادي (School system = regular)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)
- شريحة سنة التسجيل ≥ 2015 (Registration bucket ≥ 2015)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0503 (5.03%)
- **الثقة (Confidence)**: 0.9531 (95.31%)
- **الرفع (Lift)**: 7.16
- **الرافعة (Leverage)**: 0.0433
- **الاقتناع (Conviction)**: 18.46

**التفسير:** تؤكد هذه القاعدة العلاقة القوية بين الطلاب الراسبين المسجلين بعد 2015 وكونهم من مواليد 1996 فما بعد، مع علامة النجاح "ر".

**Interpretation:** This rule confirms the strong relationship between failing students registered after 2015 and being born in 1996 or later, with a success sign of "ر".

---

## 3. نتائج تطبيق خوارزمية K-Means للتجميع
## 3. Results of K-Means Clustering Algorithm Application

تم تقييم قيم k من 2 إلى 8 باستخدام مؤشر Silhouette لتحديد العدد الأمثل للـ Clusters. أظهرت النتائج أن **k = 6** هو العدد الأمثل مع أعلى معامل Silhouette.

K values from 2 to 8 were evaluated using the Silhouette index to determine the optimal number of clusters. Results showed that **k = 6** is the optimal number with the highest Silhouette coefficient.

![تقييم قيم k باستخدام مؤشر Silhouette](./silhouette_scores.png)

### 3.1 خصائص الـ Clusters المستخرجة
### 3.1 Characteristics of Extracted Clusters

بعد تطبيق K-Means، تم تقسيم البيانات إلى **6 Clusters** متجانسة. يوضح الجدول التالي خصائص كل Cluster:

After applying K-Means, the data was divided into **6 homogeneous clusters**. The following table shows the characteristics of each cluster:

| Cluster | عدد الطلاب | متوسط نسبة النجاح في الثانوية | نسبة النجاح في الجامعة |
|---------|------------|-------------------------------|----------------------|
| Cluster | Students Count | Mean High School Success Rate | University Pass Rate |
| 0 | 23,487 | 75.39% | 76.2% |
| 1 | 16,265 | 74.55% | 0.0% |
| 2 | 31,773 | 78.33% | 100.0% |
| 3 | 37,890 | 81.58% | 99.96% |
| 4 | 18 | 80.94% | 77.78% |
| 5 | 4,806 | 77.12% | 79.8% |

![ملخص الـ Clusters: نسبة النجاح وعدد الطلاب](./cluster_summary.png)

**ملاحظات مهمة:**
- **Cluster 1**: يظهر نسبة نجاح 0%، مما يشير إلى مجموعة حرجة تحتاج تدخل عاجل.
- **Cluster 2 و 3**: يظهران نسب نجاح عالية جداً (100% و 99.96%)، مما يشير إلى مجموعات ناجحة يمكن الاستفادة من ممارساتها.

**Important Notes:**
- **Cluster 1**: Shows 0% success rate, indicating a critical group requiring urgent intervention.
- **Clusters 2 and 3**: Show very high success rates (100% and 99.96%), indicating successful groups whose practices can be leveraged.

---

## 4. نتائج تطبيق خوارزمية Apriori بعد التجميع
## 4. Results of Apriori Algorithm Application After Clustering

بعد تقسيم البيانات إلى Clusters، تم تطبيق خوارزمية Apriori داخل كل Cluster على حدة. أدى هذا إلى استخراج **100 قاعدة ارتباط** أكثر تخصصاً ودقة مقارنة بالقواعد المستخرجة قبل التجميع.

After dividing the data into clusters, the Apriori algorithm was applied within each cluster separately. This resulted in extracting **100 association rules** that are more specialized and accurate compared to rules extracted before clustering.

![مقارنة عدد القواعد المستخلصة قبل وبعد التجميع](./rules_comparison.png)

### 4.1 أبرز القواعد بعد التجميع
### 4.1 Top Rules After Clustering

تم اختيار **3 قواعد** من أقوى القواعد المستخرجة بعد التجميع بناءً على أعلى نسب الثقة:

**3 rules** were selected from the strongest rules extracted after clustering based on highest confidence values:

---

### 4.1.1 القاعدة الأولى بعد التجميع (Post-Clustering Rule 1)

**Cluster**: 5

**السوابق (Antecedents):**
- الجنس = ذكر (Gender = Male)
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0210 (2.10%)
- **الثقة (Confidence)**: 0.8860 (88.60%)
- **الرفع (Lift)**: 22.06
- **الرافعة (Leverage)**: 0.0201
- **الاقتناع (Conviction)**: 8.42

**التفسير:** هذه القاعدة تظهر علاقة قوية جداً (ثقة 88.60%) داخل Cluster 5، حيث أن الطلاب الذكور مواليد 1996 فما بعد، والذين حصلوا على نسبة نجاح أقل من 70% في الثانوية، وعلامة النجاح لديهم "ر"، يرتبطون بقوة مع حالة الرسوب والنظام الثانوي العام. قيمة الرفع العالية (22.06) تشير إلى قوة هذه العلاقة مقارنة بالعلاقات العامة.

**Interpretation:** This rule shows a very strong relationship (88.60% confidence) within Cluster 5, where male students born in 1996 or later with high school success rates below 70% and a success sign of "ر" are strongly associated with failure and the general high school system. The high lift value (22.06) indicates the strength of this relationship compared to general relationships.

---

### 4.1.2 القاعدة الثانية بعد التجميع (Post-Clustering Rule 2)

**Cluster**: 5

**السوابق (Antecedents):**
- الجنس = ذكر (Gender = Male)
- النظام الدراسي = نظام تابع (School system = Affiliate)
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0210 (2.10%)
- **الثقة (Confidence)**: 0.8860 (88.60%)
- **الرفع (Lift)**: 22.06
- **الرافعة (Leverage)**: 0.0201
- **الاقتناع (Conviction)**: 8.42

**التفسير:** هذه القاعدة مشابهة للقاعدة الأولى ولكن تضيف عامل النظام الدراسي التابع، مما يؤكد العلاقة القوية بين هذه العوامل وحالة الرسوب.

**Interpretation:** This rule is similar to Rule 1 but adds the Affiliate school system factor, confirming the strong relationship between these factors and failure status.

---

### 4.1.3 القاعدة الثالثة بعد التجميع (Post-Clustering Rule 3)

**Cluster**: 5

**السوابق (Antecedents):**
- الجنس = ذكر (Gender = Male)
- علامة النجاح = ر (Success sign = ر)
- شريحة سنة الميلاد ≥ 1996 (Birth bucket ≥ 1996)
- شريحة نسبة النجاح في الثانوية < 70% (Success rate band < 70)

**النتائج (Consequents):**
- حالة الرسوب (Pass or fail? = Failed)
- النظام الدراسي = نظام تابع (School system = Affiliate)
- النظام الثانوي = ثانوية عامة (Secondary system = High school)

**المقاييس الإحصائية (Statistical Measures):**
- **الدعم (Support)**: 0.0210 (2.10%)
- **الثقة (Confidence)**: 0.8860 (88.60%)
- **الرفع (Lift)**: 22.06
- **الرافعة (Leverage)**: 0.0201
- **الاقتناع (Conviction)**: 8.42

**التفسير:** هذه القاعدة تؤكد النمط السابق مع إضافة النظام الدراسي التابع في النتائج، مما يوضح العلاقة المعقدة بين هذه العوامل.

**Interpretation:** This rule confirms the previous pattern with the addition of the Affiliate school system in the consequents, clarifying the complex relationship between these factors.

![أهم القواعد بعد التجميع (حسب قيمة الرفع)](./top_rules_after.png)

### 4.2 مقارنة القواعد المختارة
### 4.2 Comparison of Selected Rules

يوضح الرسم التالي مقارنة نسب الثقة في القواعد المختارة قبل وبعد التجميع:

The following chart compares confidence values of selected rules before and after clustering:

![مقارنة نسب الثقة في القواعد المختارة](./confidence_comparison.png)

يوضح الرسم التالي مقارنة قيم الرفع في القواعد المختارة قبل وبعد التجميع:

The following chart compares lift values of selected rules before and after clustering:

![مقارنة قيم الرفع في القواعد المختارة](./lift_comparison.png)

---

## 5. مقارنة النتائج قبل وبعد التجميع
## 5. Comparison of Results Before and After Clustering

### 5.1 مقارنة عدد القواعد المستخرجة
### 5.1 Comparison of Extracted Rules Count

| المرحلة | عدد القواعد | متوسط الثقة | متوسط الرفع |
|---------|-------------|-------------|-------------|
| Stage | Rules Count | Mean Confidence | Mean Lift |
| قبل التجميع | 30 | 0.91 | 7.56 |
| After Clustering | | | |
| بعد التجميع | 100 | 0.75 | 12.45 |
| After Clustering | | | |

**الملاحظات:**
- زيادة عدد القواعد من 30 إلى 100 قاعدة بعد التجميع.
- انخفاض متوسط الثقة قليلاً (من 0.91 إلى 0.75) ولكن مع زيادة كبيرة في متوسط الرفع (من 7.56 إلى 12.45).
- القواعد بعد التجميع أكثر تخصصاً وتستهدف شرائح محددة من الطلاب.

**Observations:**
- Increase in the number of rules from 30 to 100 after clustering.
- Slight decrease in mean confidence (from 0.91 to 0.75) but with a significant increase in mean lift (from 7.56 to 12.45).
- Post-clustering rules are more specialized and target specific student segments.

### 5.2 تأثير التجميع على جودة القواعد
### 5.2 Impact of Clustering on Rule Quality

1. **تقليل الضوضاء (Noise Reduction)**: التجميع قلل من الضوضاء في البيانات من خلال تجميع الطلاب المتشابهين، مما أدى إلى اكتشاف أنماط أكثر دقة.

2. **زيادة التخصص (Increased Specialization)**: القواعد بعد التجميع تركز على شرائح محددة من الطلاب داخل كل Cluster، مما يجعلها أكثر قابلية للتطبيق.

3. **تحسين قيمة الرفع (Improved Lift Values)**: القواعد بعد التجميع تظهر قيم رفع أعلى بكثير (حتى 22.73)، مما يشير إلى علاقات أقوى وأكثر أهمية.

1. **Noise Reduction**: Clustering reduced noise in the data by grouping similar students, leading to more accurate pattern discovery.

2. **Increased Specialization**: Post-clustering rules focus on specific student segments within each cluster, making them more applicable.

3. **Improved Lift Values**: Post-clustering rules show much higher lift values (up to 22.73), indicating stronger and more significant relationships.

---

## 6. الاستنتاجات والتوصيات
## 6. Conclusions and Recommendations

### 6.1 الاستنتاجات الرئيسية
### 6.1 Main Conclusions

1. **تأثير التجميع الإيجابي**: تطبيق K-Means قبل Apriori أدى إلى تحسين جودة القواعد المستخرجة وزيادة عددها بشكل كبير.

2. **اكتشاف أنماط متخصصة**: القواعد بعد التجميع كشفت عن أنماط أكثر تخصصاً ودقة، خاصة في Cluster 5 الذي يظهر علاقات قوية جداً (رفع يصل إلى 22.73).

3. **تحديد الشرائح الحرجة**: Cluster 1 (نسبة نجاح 0%) يحتاج تدخل عاجل، بينما Clusters 2 و 3 (نسب نجاح 100% و 99.96%) تمثل نماذج نجاح يمكن الاستفادة منها.

1. **Positive Clustering Impact**: Applying K-Means before Apriori improved the quality of extracted rules and significantly increased their number.

2. **Discovery of Specialized Patterns**: Post-clustering rules revealed more specialized and accurate patterns, especially in Cluster 5 which shows very strong relationships (lift up to 22.73).

3. **Identification of Critical Segments**: Cluster 1 (0% success rate) requires urgent intervention, while Clusters 2 and 3 (100% and 99.96% success rates) represent success models that can be leveraged.

### 6.2 التوصيات العملية
### 6.2 Practical Recommendations

1. **دعم Cluster 1**: التركيز على دعم الطلاب في Cluster 1 حيث لا تتجاوز نسبة النجاح 0%. أكثر المدن تمثيلاً: غريان.

2. **دراسة ممارسات الـ Clusters الناجحة**: دراسة ممارسات Cluster 2 (نسبة نجاح 100%) مع التركيز على تخصص Data analysis، وCluster 3 (نسبة نجاح 99.96%) مع التركيز على تخصص Accounting، لنقل الخبرات إلى بقية الـ Clusters.

3. **مراقبة الطلاب المسجلين بعد 2015**: مراقبة الطلاب المسجلين بعد 2015 حيث تصل نسبة الرسوب ضمنهم إلى 21.3%.

1. **Support Cluster 1**: Focus on supporting students in Cluster 1 where the success rate does not exceed 0%. Most represented city: غريان.

2. **Study Successful Cluster Practices**: Study practices of Cluster 2 (100% success rate) focusing on Data analysis specialization, and Cluster 3 (99.96% success rate) focusing on Accounting specialization, to transfer expertise to other clusters.

3. **Monitor Students Registered After 2015**: Monitor students registered after 2015 where the failure rate reaches 21.3%.

---

## المراجع والملفات المرجعية
## References and Reference Files

- ملف القواعد قبل التجميع: `outputs/apriori_rules_before.csv`
- ملف القواعد بعد التجميع: `outputs/apriori_rules_after_clusters.csv`
- ملخص الـ Clusters: `outputs/cluster_summary.csv`
- السكربت الرئيسي: `analysis_pipeline.py`

- Pre-clustering rules file: `outputs/apriori_rules_before.csv`
- Post-clustering rules file: `outputs/apriori_rules_after_clusters.csv`
- Cluster summary: `outputs/cluster_summary.csv`
- Main script: `analysis_pipeline.py`

