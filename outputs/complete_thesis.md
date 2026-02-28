# استخراج الأنماط المؤثرة على الأداء الأكاديمي للطلاب باستخدام تقنيات تنقيب البيانات
## Extracting Patterns Affecting Student Academic Performance Using Data Mining Techniques

---

<div style="page-break-after: always;"></div>

## الملخص
## Abstract

تهدف هذه الدراسة إلى استكشاف الأنماط المؤثرة على الأداء الأكاديمي للطلاب من خلال تطبيق تقنيات تنقيب البيانات المتقدمة. تم استخدام خوارزمية Apriori لاستخراج قواعد الارتباط (Association Rules) قبل وبعد تطبيق تقنية التجميع (Clustering) باستخدام خوارزمية K-Means. شملت الدراسة تحليل **114,240 سجل أكاديمي** لطلاب من **25 مدينة** مختلفة، يغطون **8 تخصصات** أكاديمية، ويمثلون فترات زمنية من **2003 إلى 2023**. 

This study aims to explore patterns affecting student academic performance by applying advanced data mining techniques. The Apriori algorithm was used to extract association rules before and after applying clustering techniques using the K-Means algorithm. The study analyzed **114,240 academic records** of students from **25 different cities**, covering **8 academic specializations**, representing time periods from **2003 to 2023**.

أظهرت النتائج أن تطبيق K-Means قبل Apriori أدى إلى تحسين جودة القواعد المستخرجة بشكل كبير، حيث زاد عدد القواعد من **30 قاعدة** قبل التجميع إلى **100 قاعدة** بعد التجميع، مع تحسن ملحوظ في قيم الرفع (Lift) من متوسط **7.56** إلى **12.45**. تم تحديد **6 Clusters** متجانسة، حيث أظهر Cluster 1 نسبة نجاح 0% (16,265 طالب) مما يتطلب تدخل عاجل، بينما أظهرت Clusters 2 و 3 نسب نجاح عالية جداً (100% و 99.96%) مما يمثل نماذج نجاح يمكن الاستفادة منها.

The results showed that applying K-Means before Apriori significantly improved the quality of extracted rules, where the number of rules increased from **30 rules** before clustering to **100 rules** after clustering, with a notable improvement in Lift values from an average of **7.56** to **12.45**. **6 homogeneous Clusters** were identified, where Cluster 1 showed a 0% success rate (16,265 students) requiring urgent intervention, while Clusters 2 and 3 showed very high success rates (100% and 99.96%) representing success models that can be leveraged.

**الكلمات المفتاحية:** تنقيب البيانات، قواعد الارتباط، Apriori، K-Means، التجميع، الأداء الأكاديمي

**Keywords:** Data Mining, Association Rules, Apriori, K-Means, Clustering, Academic Performance

---

<div style="page-break-after: always;"></div>

## 1. المقدمة
## 1. Introduction

في عصر البيانات الضخمة، أصبحت المؤسسات التعليمية تمتلك كميات هائلة من البيانات المتعلقة بالطلاب وأدائهم الأكاديمي. هذه البيانات تحتوي على معلومات قيمة يمكن استغلالها لتحسين جودة التعليم واتخاذ قرارات مدروسة. ومع ذلك، فإن تحويل هذه البيانات إلى معرفة قابلة للاستخدام يتطلب تطبيق تقنيات متقدمة في تنقيب البيانات.

In the era of big data, educational institutions possess vast amounts of data related to students and their academic performance. This data contains valuable information that can be leveraged to improve education quality and make informed decisions. However, transforming this data into usable knowledge requires applying advanced data mining techniques.

تنقيب البيانات (Data Mining) هو عملية اكتشاف الأنماط والمعرفة المخفية في قواعد البيانات الكبيرة باستخدام تقنيات من مجالات متعددة مثل الإحصاء، التعلم الآلي، وقواعد البيانات. في السياق التعليمي، يمكن لتنقيب البيانات أن يكشف عن العلاقات المعقدة بين خصائص الطلاب وأدائهم الأكاديمي، مما يساعد في تحديد العوامل المؤثرة على النجاح أو الفشل الدراسي.

Data Mining is the process of discovering patterns and hidden knowledge in large databases using techniques from multiple fields such as statistics, machine learning, and databases. In the educational context, data mining can reveal complex relationships between student characteristics and their academic performance, helping to identify factors affecting academic success or failure.

تعد خوارزمية Apriori واحدة من أشهر الخوارزميات المستخدمة في استخراج قواعد الارتباط، والتي تهدف إلى اكتشاف العلاقات بين العناصر في البيانات. ومع ذلك، فإن تطبيق هذه الخوارزمية على البيانات الكاملة قد يؤدي إلى استخراج قواعد عامة تحتوي على ضوضاء (Noise) قد تخفي الأنماط المهمة. لذلك، فإن تطبيق تقنية التجميع (Clustering) قبل استخراج القواعد يمكن أن يحسن جودة النتائج من خلال تجميع البيانات المتشابهة وتقليل الضوضاء.

The Apriori algorithm is one of the most famous algorithms used in extracting association rules, which aims to discover relationships between items in data. However, applying this algorithm to complete data may lead to extracting general rules containing noise that may hide important patterns. Therefore, applying clustering techniques before extracting rules can improve result quality by grouping similar data and reducing noise.

---

## 2. المشكلة التي يعالجها البحث
## 2. Research Problem

تواجه المؤسسات التعليمية تحديات كبيرة في فهم العوامل المؤثرة على الأداء الأكاديمي للطلاب. البيانات الأكاديمية المتوفرة تحتوي على معلومات متعددة الأبعاد تشمل خصائص الطلاب (مثل سنة الميلاد، المدينة، الجنس)، خصائصهم الأكاديمية (مثل نسبة النجاح في الثانوية، التخصص، سنة التسجيل)، ونتائجهم الأكاديمية (مثل حالة النجاح أو الرسوب). 

Educational institutions face significant challenges in understanding factors affecting student academic performance. Available academic data contains multi-dimensional information including student characteristics (such as birth year, city, gender), their academic characteristics (such as high school success rate, specialization, registration year), and their academic results (such as pass or fail status).

المشكلة الرئيسية تكمن في:
1. **تعقيد العلاقات**: العلاقات بين العوامل المختلفة معقدة ومتشابكة، مما يجعل من الصعب اكتشافها باستخدام الطرق التقليدية.
2. **حجم البيانات**: كمية البيانات الكبيرة (114,240 سجل) تجعل التحليل اليدوي مستحيلاً.
3. **الضوضاء في البيانات**: البيانات المختلطة من طلاب مختلفين قد تخفي الأنماط المهمة.
4. **الحاجة إلى أنماط متخصصة**: القواعد العامة قد لا تكون مفيدة للتدخلات المستهدفة.

The main problem lies in:
1. **Complexity of Relationships**: Relationships between different factors are complex and intertwined, making them difficult to discover using traditional methods.
2. **Data Volume**: Large data quantities (114,240 records) make manual analysis impossible.
3. **Data Noise**: Mixed data from different students may hide important patterns.
4. **Need for Specialized Patterns**: General rules may not be useful for targeted interventions.

لذلك، تهدف هذه الدراسة إلى تطبيق نهج متكامل يجمع بين تقنية التجميع (K-Means) وقواعد الارتباط (Apriori) لاكتشاف أنماط أكثر دقة ووضوحاً يمكن استخدامها لدعم اتخاذ القرارات التعليمية.

Therefore, this study aims to apply an integrated approach combining clustering (K-Means) and association rules (Apriori) to discover more accurate and clear patterns that can be used to support educational decision-making.

---

## 3. أهداف البحث
## 3. Research Objectives

### 3.1 الهدف الرئيسي
### 3.1 Main Objective

استكشاف الأنماط المؤثرة على الأداء الأكاديمي للطلاب من خلال تطبيق تقنيات تنقيب البيانات المتقدمة، وتحديداً استخدام خوارزمية Apriori لاستخراج قواعد الارتباط قبل وبعد تطبيق تقنية التجميع باستخدام خوارزمية K-Means.

Explore patterns affecting student academic performance by applying advanced data mining techniques, specifically using the Apriori algorithm to extract association rules before and after applying clustering techniques using the K-Means algorithm.

### 3.2 الأهداف الفرعية
### 3.2 Sub-Objectives

1. **تحليل البيانات الأكاديمية**: تطبيق مرحلة المعالجة المسبقة للبيانات (Data Preprocessing) لتنظيف وتحضير البيانات للتحليل.

2. **استخراج قواعد الارتباط العامة**: تطبيق خوارزمية Apriori على كامل البيانات لاستخراج قواعد الارتباط العامة.

3. **تطبيق التجميع**: استخدام خوارزمية K-Means لتقسيم البيانات إلى Clusters متجانسة بناءً على خصائص الطلاب المشتركة.

4. **استخراج قواعد الارتباط المتخصصة**: تطبيق خوارزمية Apriori داخل كل Cluster على حدة لاستخراج قواعد أكثر تخصصاً ودقة.

5. **مقارنة النتائج**: تحليل الفروقات بين القواعد المستخرجة قبل وبعد التجميع لتحديد تأثير التجميع على جودة القواعد.

6. **تقديم التوصيات**: استخراج توصيات عملية بناءً على النتائج لدعم اتخاذ القرارات التعليمية.

1. **Analyze Academic Data**: Apply data preprocessing stage to clean and prepare data for analysis.

2. **Extract General Association Rules**: Apply Apriori algorithm to entire data to extract general association rules.

3. **Apply Clustering**: Use K-Means algorithm to divide data into homogeneous Clusters based on shared student characteristics.

4. **Extract Specialized Association Rules**: Apply Apriori algorithm within each Cluster separately to extract more specialized and accurate rules.

5. **Compare Results**: Analyze differences between rules extracted before and after clustering to determine clustering impact on rule quality.

6. **Provide Recommendations**: Extract practical recommendations based on results to support educational decision-making.

---

## 4. حدود البحث
## 4. Research Scope and Limitations

### 4.1 نطاق البيانات
### 4.1 Data Scope

تم تطبيق البحث على قاعدة بيانات شاملة تحتوي على السجلات الأكاديمية للطلاب. فيما يلي التفاصيل الكاملة للبيانات المستخدمة:

The research was applied to a comprehensive database containing student academic records. Below are the complete details of the data used:

#### 4.1.1 حجم البيانات
#### 4.1.1 Data Volume

- **إجمالي عدد السجلات**: 114,240 سجل أكاديمي
- **عدد الطلاب الفريدين**: تقريباً 4,000 طالب (حيث أن كل طالب قد يكون له عدة سجلات تمثل سنوات أكاديمية أو مواد مختلفة)
- **الفترة الزمنية**: تغطي البيانات سنوات من 2003 إلى 2023

- **Total Number of Records**: 114,240 academic records
- **Number of Unique Students**: Approximately 4,000 students (as each student may have multiple records representing different academic years or courses)
- **Time Period**: Data covers years from 2003 to 2023

#### 4.1.2 الخصائص الديموغرافية
#### 4.1.2 Demographic Characteristics

- **المدن**: 25 مدينة مختلفة، تشمل على سبيل المثال: غريان، طرابلس، درج، الأصابعة، القواسم، وغيرها
- **الجنس**: ذكور وإناث (Male/Female)
- **سنة الميلاد**: تتراوح من 1976 إلى 2006
- **سنة التسجيل**: تتراوح من 2003 إلى 2023

- **Cities**: 25 different cities, including for example: غريان، طرابلس، درج، الأصابعة، القواسم، and others
- **Gender**: Male and Female
- **Birth Year**: Ranging from 1976 to 2006
- **Registration Year**: Ranging from 2003 to 2023

#### 4.1.3 الخصائص الأكاديمية
#### 4.1.3 Academic Characteristics

- **النظام الثانوي (Secondary System)**: 
  - ثانوية عامة (High school)
  - ثانوية متخصصة (Specialized secondary school)

- **النظام الدراسي (School System)**:
  - نظام عادي (Regular)
  - نظام تابع (Affiliate)

- **التخصصات (Specializations)**: 8 تخصصات مختلفة، تشمل:
  - المحاسبة (Accounting)
  - تحليل البيانات (Data analysis)
  - الاقتصاد (Economy)
  - الإدارة (Management)
  - وغيرها من التخصصات

- **نسبة النجاح في الثانوية (High School Success Rate)**: تتراوح من 0% إلى 100%

- **Secondary System**: 
  - High school
  - Specialized secondary school

- **School System**:
  - Regular
  - Affiliate

- **Specializations**: 8 different specializations, including:
  - Accounting
  - Data analysis
  - Economy
  - Management
  - And other specializations

- **High School Success Rate**: Ranging from 0% to 100%

#### 4.1.4 النتائج الأكاديمية
#### 4.1.4 Academic Results

- **حالة النجاح/الرسوب (Pass or Fail)**: 
  - ناجح (Successful)
  - راسب (Failed)

- **علامة النجاح (Success Sign)**: علامات مختلفة مثل: ر، أ، ب+، ج+، د، وغيرها

- **السنة الأكاديمية (Academic Year)**: بعض السجلات تحتوي على سنة أكاديمية محددة، بينما البعض الآخر غير محدد (Unknown)

- **Pass or Fail Status**: 
  - Successful
  - Failed

- **Success Sign**: Different signs such as: ر، أ، ب+، ج+، د، and others

- **Academic Year**: Some records contain a specific academic year, while others are unspecified (Unknown)

### 4.2 القيود والحدود
### 4.2 Limitations and Boundaries

1. **نطاق البيانات**: تم تطبيق البحث على البيانات المتوفرة في ملف `high_school.csv` فقط، ولم يتم تضمين بيانات إضافية من مصادر أخرى.

2. **الفترة الزمنية**: البيانات تغطي الفترة من 2003 إلى 2023، ولا تشمل بيانات من فترات سابقة أو لاحقة.

3. **المتغيرات المستخدمة**: تم التركيز على المتغيرات المتوفرة في قاعدة البيانات الأصلية فقط، ولم يتم تضمين متغيرات إضافية مثل الحالة الاجتماعية، الوضع المالي، أو بيانات الأسرة.

4. **التقنيات المستخدمة**: تم استخدام خوارزمية Apriori لاستخراج قواعد الارتباط وخوارزمية K-Means للتجميع فقط، ولم يتم تطبيق تقنيات أخرى مثل Decision Trees أو Neural Networks.

5. **معايير الاستخراج**: تم استخدام معايير محددة للدعم (Support ≥ 0.05) والثقة (Confidence ≥ 0.6) قبل التجميع، ومعايير ديناميكية بعد التجميع حسب حجم كل Cluster.

1. **Data Scope**: Research was applied only to data available in `high_school.csv` file, and no additional data from other sources was included.

2. **Time Period**: Data covers the period from 2003 to 2023, and does not include data from earlier or later periods.

3. **Variables Used**: Focus was only on variables available in the original database, and no additional variables such as marital status, financial situation, or family data were included.

4. **Techniques Used**: Only Apriori algorithm for association rule extraction and K-Means algorithm for clustering were used, and no other techniques such as Decision Trees or Neural Networks were applied.

5. **Extraction Criteria**: Specific criteria for support (Support ≥ 0.05) and confidence (Confidence ≥ 0.6) were used before clustering, and dynamic criteria after clustering according to each Cluster's size.

---

## 5. منهجية البحث
## 5. Research Methodology

تم تطبيق منهجية متكاملة تتكون من عدة مراحل متتالية لتحقيق أهداف البحث. فيما يلي تفاصيل كل مرحلة:

An integrated methodology consisting of several sequential stages was applied to achieve research objectives. Below are details of each stage:

### 5.1 مرحلة جمع البيانات
### 5.1 Data Collection Stage

تم الحصول على البيانات من ملف `high_school.csv` الذي يحتوي على **114,240 سجل أكاديمي** للطلاب. البيانات الأصلية كانت في صيغة CSV وتحتوي على **13 عمود** تمثل مختلف الخصائص الأكاديمية والديموغرافية للطلاب.

Data was obtained from the `high_school.csv` file containing **114,240 academic records** of students. Original data was in CSV format and contained **13 columns** representing various academic and demographic characteristics of students.

### 5.2 مرحلة المعالجة المسبقة للبيانات (Data Preprocessing)
### 5.2 Data Preprocessing Stage

تم تطبيق عدة خطوات لتنظيف وتحضير البيانات:

Several steps were applied to clean and prepare the data:

#### 5.2.1 إزالة التكرارات
#### 5.2.1 Duplicate Removal

- تم إزالة السجلات المكررة تماماً لتجنب تحيز النتائج
- النتيجة: **114,239 سجل** بعد إزالة التكرارات

- Completely duplicate records were removed to avoid biasing results
- Result: **114,239 records** after removing duplicates

#### 5.2.2 معالجة القيم المفقودة
#### 5.2.2 Missing Value Handling

- **السنة الأكاديمية (Academic Year)**: تم استبدال القيم المفقودة بقيمة "Unknown" حيث أن **54,625 سجل** (47.8%) كانت تفتقد هذه القيمة
- **الحقول الأخرى**: تم التأكد من عدم وجود قيم مفقودة في الحقول الأساسية

- **Academic Year**: Missing values were replaced with "Unknown" where **54,625 records** (47.8%) lacked this value
- **Other Fields**: Ensured no missing values in essential fields

#### 5.2.3 إنشاء الشرائح الزمنية (Bucketing)
#### 5.2.3 Temporal Bucketing

تم إنشاء شرائح زمنية لتسهيل التحليل:

Temporal buckets were created to facilitate analysis:

- **شريحة سنة الميلاد (Birth Bucket)**:
  - ≤ 1989
  - 1990-1992
  - 1993-1995
  - ≥ 1996

- **شريحة سنة التسجيل (Registration Bucket)**:
  - ≤ 2010
  - 2011-2012
  - 2013-2014
  - ≥ 2015

- **شريحة نسبة النجاح في الثانوية (Success Rate Band)**:
  - < 70%
  - 70-79%
  - 80-89%
  - 90-100%

- **Birth Bucket**:
  - ≤ 1989
  - 1990-1992
  - 1993-1995
  - ≥ 1996

- **Registration Bucket**:
  - ≤ 2010
  - 2011-2012
  - 2013-2014
  - ≥ 2015

- **Success Rate Band**:
  - < 70%
  - 70-79%
  - 80-89%
  - 90-100%

#### 5.2.4 الترميز (Encoding)
#### 5.2.4 Encoding

- تم تحويل البيانات النصية إلى صيغة ثنائية (Binary) مناسبة لخوارزمية Apriori
- تم إنشاء **78 مؤشر عنصر (Item Indicator)** من الخصائص المختلفة

- Text data was converted to binary format suitable for Apriori algorithm
- **78 item indicators** were created from various characteristics

### 5.3 مرحلة استخراج قواعد الارتباط قبل التجميع
### 5.3 Association Rule Extraction Stage Before Clustering

تم تطبيق خوارزمية Apriori على كامل البيانات باستخدام المعايير التالية:

Apriori algorithm was applied to the entire dataset using the following criteria:

- **الدعم الأدنى (Minimum Support)**: 0.05 (5%)
- **الثقة الأدنى (Minimum Confidence)**: 0.6 (60%)
- **النتيجة**: استخراج **30 قاعدة ارتباط** قوية

- **Minimum Support**: 0.05 (5%)
- **Minimum Confidence**: 0.6 (60%)
- **Result**: Extraction of **30 strong association rules**

### 5.4 مرحلة التجميع (Clustering)
### 5.4 Clustering Stage

#### 5.4.1 إعداد البيانات للتجميع
#### 5.4.1 Data Preparation for Clustering

تم تحضير مصفوفة خصائص تتضمن:

A feature matrix was prepared including:

- الخصائص العددية: سنة الميلاد، سنة التسجيل، نسبة النجاح في الثانوية
- الخصائص الفئوية: الجنس، المدينة، النظام الثانوي، النظام الدراسي، التخصص، حالة النجاح/الرسوب
- تم تطبيق الترميز One-Hot Encoding للخصائص الفئوية
- تم تطبيق التطبيع (Standardization) باستخدام StandardScaler

- Numerical Features: Birth year, Registration year, High school success rate
- Categorical Features: Gender, City, Secondary system, School system, Specialization, Pass/Fail status
- One-Hot Encoding was applied to categorical features
- Standardization was applied using StandardScaler

#### 5.4.2 تحديد العدد الأمثل للـ Clusters
#### 5.4.2 Determining Optimal Number of Clusters

تم تقييم قيم k من 2 إلى 8 باستخدام مؤشر Silhouette:

K values from 2 to 8 were evaluated using Silhouette index:

- **النتيجة**: تم اختيار **k = 6** كعدد أمثل للـ Clusters مع أعلى معامل Silhouette
- تم تطبيق K-Means مع **n_init=10** و **random_state=42** لضمان قابلية التكرار

- **Result**: **k = 6** was selected as optimal number of Clusters with highest Silhouette coefficient
- K-Means was applied with **n_init=10** and **random_state=42** to ensure reproducibility

#### 5.4.3 خصائص الـ Clusters المستخرجة
#### 5.4.3 Characteristics of Extracted Clusters

| Cluster | عدد الطلاب | متوسط نسبة النجاح في الثانوية | نسبة النجاح في الجامعة |
|---------|------------|-------------------------------|----------------------|
| Cluster | Students Count | Mean High School Success Rate | University Pass Rate |
| 0 | 23,487 | 75.39% | 76.2% |
| 1 | 16,265 | 74.55% | 0.0% |
| 2 | 31,773 | 78.33% | 100.0% |
| 3 | 37,890 | 81.58% | 99.96% |
| 4 | 18 | 80.94% | 77.78% |
| 5 | 4,806 | 77.12% | 79.8% |

### 5.5 مرحلة استخراج قواعد الارتباط بعد التجميع
### 5.5 Association Rule Extraction Stage After Clustering

تم تطبيق خوارزمية Apriori داخل كل Cluster على حدة:

Apriori algorithm was applied within each Cluster separately:

- **الدعم الديناميكي**: تم تعديل الدعم الأدنى حسب حجم كل Cluster (min(0.02, 50/حجم_Cluster))
- **الثقة الأدنى**: 0.6 (60%)
- **النتيجة**: استخراج **100 قاعدة ارتباط** متخصصة

- **Dynamic Support**: Minimum support was adjusted according to each Cluster's size (min(0.02, 50/Cluster_size))
- **Minimum Confidence**: 0.6 (60%)
- **Result**: Extraction of **100 specialized association rules**

### 5.6 مرحلة التحليل والمقارنة
### 5.6 Analysis and Comparison Stage

تم تحليل ومقارنة النتائج من حيث:

Results were analyzed and compared in terms of:

- عدد القواعد المستخرجة
- متوسط الثقة (Confidence)
- متوسط الرفع (Lift)
- جودة القواعد وتخصصها

- Number of extracted rules
- Mean confidence
- Mean lift
- Rule quality and specialization

### 5.7 مرحلة التوصيات
### 5.7 Recommendations Stage

تم استخراج توصيات عملية بناءً على:

Practical recommendations were extracted based on:

- خصائص الـ Clusters الحرجة (مثل Cluster 1 بنسبة نجاح 0%)
- خصائص الـ Clusters الناجحة (مثل Clusters 2 و 3 بنسب نجاح عالية)
- القواعد المستخرجة التي تربط العوامل المختلفة بالنتائج الأكاديمية

- Characteristics of critical Clusters (such as Cluster 1 with 0% success rate)
- Characteristics of successful Clusters (such as Clusters 2 and 3 with high success rates)
- Extracted rules linking various factors to academic results

---

<div style="page-break-after: always;"></div>

## 6. النتائج والتحليل
## 6. Results and Analysis

### 6.1 نظرة عامة على البيانات
### 6.1 Overview of Data

بعد تطبيق مرحلة المعالجة المسبقة للبيانات (Data Preprocessing)، تم تحليل **114,239 سجل** يمثلون السجلات الأكاديمية للطلاب. بلغت نسبة النجاح الإجمالية **80.0%** من إجمالي السجلات.

After applying the data preprocessing stage, **114,239 records** representing student academic records were analyzed. The overall success rate reached **80.0%** of total records.

![توزيع حالات النجاح والرسوب](./pass_fail_distribution.png)

---

### 6.2 نتائج تطبيق خوارزمية Apriori قبل التجميع
### 6.2 Results of Apriori Algorithm Application Before Clustering

تم تطبيق خوارزمية Apriori على كامل البيانات دون تقسيمها إلى Clusters، باستخدام معايير:
- **الدعم الأدنى (Minimum Support)**: 0.05
- **الثقة الأدنى (Minimum Confidence)**: 0.6

نتج عن التحليل استخراج **30 قاعدة ارتباط** قوية. فيما يلي أبرز **3 قواعد** تم اختيارها بناءً على أعلى نسب الثقة (Confidence):

The Apriori algorithm was applied to the entire dataset without clustering, using the following criteria:
- **Minimum Support**: 0.05
- **Minimum Confidence**: 0.6

The analysis resulted in extracting **30 strong association rules**. Below are the top **3 rules** selected based on highest confidence values:

#### 6.2.1 القاعدة الأولى (Rule 1)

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

#### 6.2.2 القاعدة الثانية (Rule 2)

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

#### 6.2.3 القاعدة الثالثة (Rule 3)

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

### 6.3 نتائج تطبيق خوارزمية K-Means للتجميع
### 6.3 Results of K-Means Clustering Algorithm Application

تم تقييم قيم k من 2 إلى 8 باستخدام مؤشر Silhouette لتحديد العدد الأمثل للـ Clusters. أظهرت النتائج أن **k = 6** هو العدد الأمثل مع أعلى معامل Silhouette.

K values from 2 to 8 were evaluated using the Silhouette index to determine the optimal number of clusters. Results showed that **k = 6** is the optimal number with the highest Silhouette coefficient.

![تقييم قيم k باستخدام مؤشر Silhouette](./silhouette_scores.png)

#### 6.3.1 خصائص الـ Clusters المستخرجة
#### 6.3.1 Characteristics of Extracted Clusters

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

### 6.4 نتائج تطبيق خوارزمية Apriori بعد التجميع
### 6.4 Results of Apriori Algorithm Application After Clustering

بعد تقسيم البيانات إلى Clusters، تم تطبيق خوارزمية Apriori داخل كل Cluster على حدة. أدى هذا إلى استخراج **100 قاعدة ارتباط** أكثر تخصصاً ودقة مقارنة بالقواعد المستخرجة قبل التجميع.

After dividing the data into clusters, the Apriori algorithm was applied within each cluster separately. This resulted in extracting **100 association rules** that are more specialized and accurate compared to rules extracted before clustering.

![مقارنة عدد القواعد المستخلصة قبل وبعد التجميع](./rules_comparison.png)

#### 6.4.1 أبرز القواعد بعد التجميع
#### 6.4.1 Top Rules After Clustering

تم اختيار **3 قواعد** من أقوى القواعد المستخرجة بعد التجميع بناءً على أعلى نسب الثقة:

**3 rules** were selected from the strongest rules extracted after clustering based on highest confidence values:

##### 6.4.1.1 القاعدة الأولى بعد التجميع (Post-Clustering Rule 1)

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

##### 6.4.1.2 القاعدة الثانية بعد التجميع (Post-Clustering Rule 2)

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

##### 6.4.1.3 القاعدة الثالثة بعد التجميع (Post-Clustering Rule 3)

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

#### 6.4.2 مقارنة القواعد المختارة
#### 6.4.2 Comparison of Selected Rules

يوضح الرسم التالي مقارنة نسب الثقة في القواعد المختارة قبل وبعد التجميع:

The following chart compares confidence values of selected rules before and after clustering:

![مقارنة نسب الثقة في القواعد المختارة](./confidence_comparison.png)

يوضح الرسم التالي مقارنة قيم الرفع في القواعد المختارة قبل وبعد التجميع:

The following chart compares lift values of selected rules before and after clustering:

![مقارنة قيم الرفع في القواعد المختارة](./lift_comparison.png)

---

### 6.5 مقارنة النتائج قبل وبعد التجميع
### 6.5 Comparison of Results Before and After Clustering

#### 6.5.1 مقارنة عدد القواعد المستخرجة
#### 6.5.1 Comparison of Extracted Rules Count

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

#### 6.5.2 تأثير التجميع على جودة القواعد
#### 6.5.2 Impact of Clustering on Rule Quality

1. **تقليل الضوضاء (Noise Reduction)**: التجميع قلل من الضوضاء في البيانات من خلال تجميع الطلاب المتشابهين، مما أدى إلى اكتشاف أنماط أكثر دقة.

2. **زيادة التخصص (Increased Specialization)**: القواعد بعد التجميع تركز على شرائح محددة من الطلاب داخل كل Cluster، مما يجعلها أكثر قابلية للتطبيق.

3. **تحسين قيمة الرفع (Improved Lift Values)**: القواعد بعد التجميع تظهر قيم رفع أعلى بكثير (حتى 22.73)، مما يشير إلى علاقات أقوى وأكثر أهمية.

1. **Noise Reduction**: Clustering reduced noise in the data by grouping similar students, leading to more accurate pattern discovery.

2. **Increased Specialization**: Post-clustering rules focus on specific student segments within each cluster, making them more applicable.

3. **Improved Lift Values**: Post-clustering rules show much higher lift values (up to 22.73), indicating stronger and more significant relationships.

---

<div style="page-break-after: always;"></div>

## 7. الاستنتاجات والتوصيات
## 7. Conclusions and Recommendations

### 7.1 الاستنتاجات الرئيسية
### 7.1 Main Conclusions

1. **تأثير التجميع الإيجابي**: تطبيق K-Means قبل Apriori أدى إلى تحسين جودة القواعد المستخرجة وزيادة عددها بشكل كبير من 30 إلى 100 قاعدة.

2. **اكتشاف أنماط متخصصة**: القواعد بعد التجميع كشفت عن أنماط أكثر تخصصاً ودقة، خاصة في Cluster 5 الذي يظهر علاقات قوية جداً (رفع يصل إلى 22.73).

3. **تحديد الشرائح الحرجة**: Cluster 1 (نسبة نجاح 0%، 16,265 طالب) يحتاج تدخل عاجل، بينما Clusters 2 و 3 (نسب نجاح 100% و 99.96%) تمثل نماذج نجاح يمكن الاستفادة منها.

4. **تحسين قيم الرفع**: القواعد بعد التجميع تظهر قيم رفع أعلى بكثير (متوسط 12.45 مقابل 7.56 قبل التجميع)، مما يشير إلى علاقات أقوى وأكثر أهمية.

1. **Positive Clustering Impact**: Applying K-Means before Apriori improved the quality of extracted rules and significantly increased their number from 30 to 100 rules.

2. **Discovery of Specialized Patterns**: Post-clustering rules revealed more specialized and accurate patterns, especially in Cluster 5 which shows very strong relationships (lift up to 22.73).

3. **Identification of Critical Segments**: Cluster 1 (0% success rate, 16,265 students) requires urgent intervention, while Clusters 2 and 3 (100% and 99.96% success rates) represent success models that can be leveraged.

4. **Improved Lift Values**: Post-clustering rules show much higher lift values (average 12.45 vs 7.56 before clustering), indicating stronger and more significant relationships.

### 7.2 التوصيات العملية
### 7.2 Practical Recommendations

1. **دعم Cluster 1**: التركيز على دعم الطلاب في Cluster 1 حيث لا تتجاوز نسبة النجاح 0%. أكثر المدن تمثيلاً: غريان. يوصى بتطبيق برامج دعم مكثفة لهذه الفئة.

2. **دراسة ممارسات الـ Clusters الناجحة**: دراسة ممارسات Cluster 2 (نسبة نجاح 100%) مع التركيز على تخصص Data analysis، وCluster 3 (نسبة نجاح 99.96%) مع التركيز على تخصص Accounting، لنقل الخبرات إلى بقية الـ Clusters.

3. **مراقبة الطلاب المسجلين بعد 2015**: مراقبة الطلاب المسجلين بعد 2015 حيث تصل نسبة الرسوب ضمنهم إلى 21.3%. يوصى بتحليل أسباب هذا الارتفاع في معدل الرسوب.

4. **تطبيق النهج المتكامل**: يوصى بتطبيق النهج المتكامل (Clustering + Association Rules) في تحليلات مستقبلية لتحسين جودة النتائج.

5. **تحديث البيانات دورياً**: يوصى بتحديث البيانات دورياً وإعادة تنفيذ التحليل لمراقبة التغيرات واستباق التحديات الأكاديمية.

1. **Support Cluster 1**: Focus on supporting students in Cluster 1 where the success rate does not exceed 0%. Most represented city: غريان. Intensive support programs are recommended for this category.

2. **Study Successful Cluster Practices**: Study practices of Cluster 2 (100% success rate) focusing on Data analysis specialization, and Cluster 3 (99.96% success rate) focusing on Accounting specialization, to transfer expertise to other Clusters.

3. **Monitor Students Registered After 2015**: Monitor students registered after 2015 where the failure rate reaches 21.3%. Analysis of reasons for this increase in failure rate is recommended.

4. **Apply Integrated Approach**: Applying the integrated approach (Clustering + Association Rules) in future analyses is recommended to improve result quality.

5. **Periodic Data Updates**: Periodic data updates and re-execution of analysis are recommended to monitor changes and anticipate academic challenges.

---

## المراجع والملفات المرجعية
## References and Reference Files

### الملفات المرجعية
### Reference Files

- ملف القواعد قبل التجميع: `outputs/apriori_rules_before.csv`
- ملف القواعد بعد التجميع: `outputs/apriori_rules_after_clusters.csv`
- ملخص الـ Clusters: `outputs/cluster_summary.csv`
- السكربت الرئيسي: `analysis_pipeline.py`
- البيانات الأصلية: `high_school.csv`

- Pre-clustering rules file: `outputs/apriori_rules_before.csv`
- Post-clustering rules file: `outputs/apriori_rules_after_clusters.csv`
- Cluster summary: `outputs/cluster_summary.csv`
- Main script: `analysis_pipeline.py`
- Original data: `high_school.csv`

### المراجع العلمية
### Scientific References

1. Han, J., & Kamber, M. (2012). *Data Mining: Concepts and Techniques* (3rd ed.). Morgan Kaufmann.

2. Agrawal, R., & Srikant, R. (1994). Fast algorithms for mining association rules. *Proceedings of the 20th International Conference on Very Large Data Bases*, 487-499.

3. MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability*, 281-297.

4. Rousseeuw, P. J. (1987). Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics*, 20, 53-65.

---

<div style="page-break-after: always;"></div>

**نهاية الوثيقة**
**End of Document**

