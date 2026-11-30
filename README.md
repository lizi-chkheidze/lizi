1.	მოცემულია ფაილი 01.csv, რომელშიც სვეტი  Attack  არის დამოკიდებული სვეტი(მიუთითებს  კიბერშეტევა მოხდა  თუ არა), უპასუხეთ ქვევით მოცემულ კითხვებს (5 ქულა)
•	შეამოწმეთ  შეიცავენ სვეტები გამოტოვებულ ელემენტებს თუ არა და შეავსეთ  მედიანით. დაყავით მონაცემები  სატრენინგოდ და სატესტოდ,  სატესტო ზომად აიღეთ 25% და მოახდინეთ X  სვეტების სკალირება RobustScaler  ის გამოყენებით (1 ქულა)
•	გამოიყენეთ ალგორითმი  LogisticRegression ბიბლიოთეკიდან sklearn.linear_model და ააგეთ roc_curve  -გამოთვალეთ ასევე სატესტო score  და აჩვენეთ რამდენად კარგი მოდელი გამოვიდა-აღწერეთ თქვენი სიტყვებით (4 ქულა)


import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import (
    ConfusionMatrixDisplay,
    classification_report,
    confusion_matrix,
    roc_auc_score,
    roc_curve,
)
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import RobustScaler

# 1. ჩატვირთვა და გამოტოვებული მნიშვნელობების შემოწმება/შევსება
df1 = pd.read_csv("01.csv")
print("გამოტოვებული მნიშვნელობები (01.csv):\n", df1.isnull().sum())

# რიცხვითი სვეტების შევსება მედიანით
num_cols_1 = df1.select_dtypes(include=[np.number]).columns
df1[num_cols_1] = df1[num_cols_1].fillna(df1[num_cols_1].median())

# საჭიროების შემთხვევაში კატეგორიული ნიშნების one-hot კოდირება
target_1 = "Attack"
X1 = pd.get_dummies(df1.drop(columns=[target_1]), drop_first=True)
y1 = df1[target_1]

# 2. გაყოფა (25% სატესტო) და RobustScaler
X1_train, X1_test, y1_train, y1_test = train_test_split(
    X1, y1, test_size=0.25, random_state=42, stratify=y1
)

scaler1 = RobustScaler()
X1_train_scaled = scaler1.fit_transform(X1_train)
X1_test_scaled = scaler1.transform(X1_test)

# 3. LogisticRegression და შეფასება
log_reg = LogisticRegression(max_iter=1000, random_state=42)
log_reg.fit(X1_train_scaled, y1_train)

test_score_1 = log_reg.score(X1_test_scaled, y1_test)
y1_prob = log_reg.predict_proba(X1_test_scaled)[:, 1]
y1_pred = log_reg.predict(X1_test_scaled)
auc_score = roc_auc_score(y1_test, y1_prob)

print(f"\nსატესტო Score (Accuracy): {test_score_1:.4f}")
print(f"ROC AUC Score: {auc_score:.4f}")
print("\nClassification Report:\n", classification_report(y1_test, y1_pred))

# 4. ROC Curve-ის აგება
fpr, tpr, thresholds = roc_curve(y1_test, y1_prob)

plt.figure(figsize=(7, 5))
plt.plot(fpr, tpr, label=f"Logistic Regression (AUC = {auc_score:.3f})")
plt.plot([0, 1], [0, 1], linestyle="--", label="Random Guess")
plt.xlabel("False Positive Rate (FPR)")
plt.ylabel("True Positive Rate (TPR)")
plt.title("ROC Curve — Attack Prediction")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()

# დამატებით Confusion Matrix
ConfusionMatrixDisplay.from_predictions(y1_test, y1_pred)
plt.title("Confusion Matrix — Attack")
plt.tight_layout()
plt.show()
2. მოცემულია ფაილი 02.csv, რომელშიც მიზნობრივი ცვლადი არის  Server_Status-ამოცანის მიზანია  მოხდეს სერვერის სტატუსის კლასიფიკაცის  შემდეგი მოცემულობით( 0=Normal, 1=Warning, 2=Critical),უპასუხეთ  ქვევით მოცემულ კითხვებს  (5  ქულა)
•	შეამოწმეთ არის თუ არა გამოტოვებული  მონაცემები სვეტებში და შეავსეთ შესაბამისი სვეტების მედიანით (1 ქულა)
•	Pipeline  ის გამოყენებით  გააერთიანეთ ორი  პროცედურა  : StandardScaler  და  GaussianNB(ბიბლიოთეკიდან sklearn.naive_bayes)  , და გამოთვალეთ სატესტო score-სატესტო ზომად აიღეთ  25% (4 ქულა)
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.metrics import ConfusionMatrixDisplay, classification_report
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

# 1. ჩატვირთვა და გამოტოვებული მნიშვნელობების შევსება მედიანით
df2 = pd.read_csv("02.csv")
print("გამოტოვებული მნიშვნელობები (02.csv):\n", df2.isnull().sum())

num_cols_2 = df2.select_dtypes(include=[np.number]).columns
df2[num_cols_2] = df2[num_cols_2].fillna(df2[num_cols_2].median())

target_2 = "Server_Status"
X2 = pd.get_dummies(df2.drop(columns=[target_2]), drop_first=True)
y2 = df2[target_2]

# 2. გაყოფა (25% სატესტო)
X2_train, X2_test, y2_train, y2_test = train_test_split(
    X2, y2, test_size=0.25, random_state=42, stratify=y2
)

# 3. Pipeline: StandardScaler + GaussianNB
pipe_nb = Pipeline(
    [("scaler", StandardScaler()), ("nb", GaussianNB())]
)

pipe_nb.fit(X2_train, y2_train)
test_score_2 = pipe_nb.score(X2_test, y2_test)
y2_pred = pipe_nb.predict(X2_test)

print(f"\nPipeline სატესტო Score: {test_score_2:.4f}")
print(
    "\nClassification Report (0=Normal, 1=Warning, 2=Critical):\n",
    classification_report(
        y2_test,
        y2_pred,
        target_names=["Normal (0)", "Warning (1)", "Critical (2)"],
    ),
)

ConfusionMatrixDisplay.from_predictions(
    y2_test,
    y2_pred,
    display_labels=["Normal", "Warning", "Critical"],
)
plt.title("Confusion Matrix — Server_Status")
plt.tight_layout()	
plt.show()

3. მოცემულია ფაილი 03.csv, რომლის მიზანიც  არის რეგრესიის გამოყენებით მოახდინოთ Traffic_GB  ის პროგნოზირება  (  მიზნობრივი ცვლადი არის Traffic_GB), უპასუხეთ ქვევით მოცემულ კითხვას (5 ქულა)
•	დაყავით მონაცემები სატრენინგოდ და სატესტოდ,  სკალირებისთვის გამოიყენეთ MinMaxScaler  და გამოიყენეთ Ridge  ის ალგორითმი  ბიბლიოთეკიდან  sklearn.linear_model,შეაფასეთ რამდენად კარგი მოდელი გამოვიდა და ახალი მონაცემისთვის გამოთვალეთ პროგნოზირებული მნიშვნელობა
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.linear_model import Ridge
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import MinMaxScaler

# 1. ჩატვირთვა და დამუშავება
df3 = pd.read_csv("03.csv")
print("გამოტოვებული მნიშვნელობები (03.csv):\n", df3.isnull().sum())

num_cols_3 = df3.select_dtypes(include=[np.number]).columns
df3[num_cols_3] = df3[num_cols_3].fillna(df3[num_cols_3].median())

target_3 = "Traffic_GB"
X3 = pd.get_dummies(df3.drop(columns=[target_3]), drop_first=True)
y3 = df3[target_3]

X3_train, X3_test, y3_train, y3_test = train_test_split(
    X3, y3, test_size=0.2, random_state=42
)

# 2. MinMaxScaler + Ridge
scaler3 = MinMaxScaler()
X3_train_scaled = scaler3.fit_transform(X3_train)
X3_test_scaled = scaler3.transform(X3_test)

ridge = Ridge(alpha=1.0, random_state=42)
ridge.fit(X3_train_scaled, y3_train)

y3_pred = ridge.predict(X3_test_scaled)
r2_3 = r2_score(y3_test, y3_pred)
mae_3 = mean_absolute_error(y3_test, y3_pred)
rmse_3 = np.sqrt(mean_squared_error(y3_test, y3_pred))

print(f"\nRidge R² Score: {r2_3:.4f}")
print(f"MAE: {mae_3:.4f}")
print(f"RMSE: {rmse_3:.4f}")

# 3. პროგნოზი ახალი მონაცემისთვის (ჩაანაცვლეთ რეალური მნიშვნელობებით)
new_data_3 = pd.DataFrame([X3.median().to_dict()])
new_data_3_scaled = scaler3.transform(new_data_3)
pred_new_3 = ridge.predict(new_data_3_scaled)
print(f"პროგნოზირებული Traffic_GB ახალი მონაცემისთვის: {pred_new_3[0]:.4f}")

# 4. ვიზუალიზაცია: რეალური vs პროგნოზირებული
plt.figure(figsize=(6, 6))
plt.scatter(y3_test, y3_pred, alpha=0.7)
lims = [min(y3_test.min(), y3_pred.min()), max(y3_test.max(), y3_pred.max())]
plt.plot(lims, lims, "--")
plt.xlabel("Actual Traffic_GB")
plt.ylabel("Predicted Traffic_GB")
plt.title("Ridge Regression: Actual vs Predicted")
plt.grid(True)
plt.tight_layout()
plt.show()

1.	4. მოცემულია ფაილი 04.csv, რომელშიც რეგრსიის გამოყენებით  უნდა მოახდნოთ Energy_kWh ის სვეტის პროგნოზირება, უპასუხეთ ქვევით მოცემულ კითხვებს (5 ქულა)
•	შეამოწმეთ გამოტოვებული მონაცემები და შეავსეთ მედიანით. გამოთვალეთ კორელაციის მატრიცა  და შეამოწმეთ რომელ სვეტებს შორის არსებობს მაღალი კორელაცია (კოეფიციენტის აბსოლიტური მნიშვნელობა იყოს 0.65  ზე მეტი ) (1 ქულა)
•	დაყავით მონაცემები სატრენინგო და სატესტოდ, სატესტო ზომა იყოს 20%, სკალირება განახორციელეთ StandardScaler ის გამოყენებით და PCA ით შეამცირეთ განზომილება 2 სვეტამდე-  გამოიყენეთ LinearRegression ის მოდელი  ბიბლიოთეკიდან sklearn.linear_model  - რამდენად კარგი  მოდელი გამოვიდა? ახალ მონაცემებზე დაყრდნობით გამოთვალეთ პროგნოზირებული მნიშვნელობა (4 ქულა ) 

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.decomposition import PCA
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler

# 1. გამოტოვებული მნიშვნელობების შევსება მედიანით
df4 = pd.read_csv("04.csv")
print("გამოტოვებული მნიშვნელობები (04.csv):\n", df4.isnull().sum())

num_cols_4 = df4.select_dtypes(include=[np.number]).columns
df4[num_cols_4] = df4[num_cols_4].fillna(df4[num_cols_4].median())

# 2. კორელაციის მატრიცა და |r| > 0.65 წყვილები
corr_matrix = df4[num_cols_4].corr()
print("\nკორელაციის მატრიცა:\n", corr_matrix.round(3))

print("\nსვეტთა წყვილები მაღალი კორელაციით (|r| > 0.65):")
high_corr_pairs = []
cols = corr_matrix.columns
for i in range(len(cols)):
    for j in range(i + 1, len(cols)):
        val = corr_matrix.iloc[i, j]
        if abs(val) > 0.65:
            high_corr_pairs.append((cols[i], cols[j], round(val, 4)))

for c1, c2, val in high_corr_pairs:
    print(f"  {c1} <-> {c2}: r = {val}")

# Heatmap
plt.figure(figsize=(8, 6))
plt.imshow(corr_matrix, cmap="coolwarm", vmin=-1, vmax=1)
plt.colorbar(label="Correlation")
plt.xticks(range(len(cols)), cols, rotation=45, ha="right")
plt.yticks(range(len(cols)), cols)
plt.title("Correlation Matrix (04.csv)")
plt.tight_layout()
plt.show()

# 3. გაყოფა (20% სატესტო), StandardScaler, PCA(2) და LinearRegression
target_4 = "Energy_kWh"
X4 = pd.get_dummies(df4.drop(columns=[target_4]), drop_first=True)
y4 = df4[target_4]

X4_train, X4_test, y4_train, y4_test = train_test_split(
    X4, y4, test_size=0.20, random_state=42
)

scaler4 = StandardScaler()
X4_train_scaled = scaler4.fit_transform(X4_train)
X4_test_scaled = scaler4.transform(X4_test)

pca = PCA(n_components=2, random_state=42)
X4_train_pca = pca.fit_transform(X4_train_scaled)
X4_test_pca = pca.transform(X4_test_scaled)

print(
    "\nPCA Explained Variance Ratio:",
    np.round(pca.explained_variance_ratio_, 4),
    "| ჯამური:",
    round(pca.explained_variance_ratio_.sum(), 4),
)

lin_reg = LinearRegression()
lin_reg.fit(X4_train_pca, y4_train)

y4_pred = lin_reg.predict(X4_test_pca)
r2_4 = r2_score(y4_test, y4_pred)
mae_4 = mean_absolute_error(y4_test, y4_pred)
rmse_4 = np.sqrt(mean_squared_error(y4_test, y4_pred))

print(f"LinearRegression (PCA=2) R² Score: {r2_4:.4f}")
print(f"MAE: {mae_4:.4f}")
print(f"RMSE: {rmse_4:.4f}")

# 4. პროგნოზი ახალი მონაცემისთვის (ჩაანაცვლეთ რეალური მნიშვნელობებით)
new_data_4 = pd.DataFrame([X4.median().to_dict()])
new_data_4_pca = pca.transform(scaler4.transform(new_data_4))
pred_new_4 = lin_reg.predict(new_data_4_pca)
print(f"პროგნოზირებული Energy_kWh ახალი მონაცემისთვის: {pred_new_4[0]:.4f}")

1.	5. მოცემულია  ფაილი 05.csv, რომელზე დაყრდნობითაც უნდა მოახდინოთ ქსელის მომხმარებელთა სეგმენტაცია(კლასტერინგ), დაადგინეთ scatter ჩარტით რამდენი კლასტერია,  იპოვეთ KMeans  ის  მეშვეობით შესაბამისი კლასტერი და ჩასვით თავდაპირველ ცხრილში,აგრეთვე განალაგეთ ცენტრები დიაგრამაზე (5 ქულა)

import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
from sklearn.cluster import KMeans

# 1. ჩატვირთვა და გამოტოვებული მნიშვნელობების შევსება
df5 = pd.read_csv("05.csv")
num_cols_5 = df5.select_dtypes(include=[np.number]).columns
df5[num_cols_5] = df5[num_cols_5].fillna(df5[num_cols_5].median())

# ვიზუალიზაციისთვის ავიღოთ პირველი ორი რიცხვითი სვეტი (ან მიუთითეთ კონკრეტული სვეტების სახელები)
feat_x, feat_y = num_cols_5[0], num_cols_5[1]

plt.figure(figsize=(7, 5))
plt.scatter(df5[feat_x], df5[feat_y], alpha=0.7)
plt.xlabel(feat_x)
plt.ylabel(feat_y)
plt.title("Initial Scatter Plot (05.csv)")
plt.grid(True)
plt.tight_layout()
plt.show()

# 2. კლასტერების რაოდენობა (ჩაანაცვლეთ scatter ჩარტით დადგენილი k-თი, მაგ. k=3)
k = 3
X5 = df5[num_cols_5]

kmeans = KMeans(n_clusters=k, random_state=42, n_init=10)
df5["Cluster"] = kmeans.fit_predict(X5)

print("კლასტერების განაწილება:\n", df5["Cluster"].value_counts().sort_index())
print("\nთავდაპირველი ცხრილი დამატებული Cluster სვეტით:\n", df5.head(10))

# ცხრილის შენახვა ახალ ფაილში (სურვილისამებრ)
df5.to_csv("05_clustered.csv", index=False)

# 3. კლასტერებისა და ცენტროიდების განლაგება დიაგრამაზე
idx_x = list(num_cols_5).index(feat_x)
idx_y = list(num_cols_5).index(feat_y)
centers = kmeans.cluster_centers_

plt.figure(figsize=(8, 6))
scatter = plt.scatter(
    df5[feat_x], df5[feat_y], c=df5["Cluster"], cmap="viridis", alpha=0.75
)
plt.scatter(
    centers[:, idx_x],
    centers[:, idx_y],
    c="red",
    marker="X",
    s=220,
    edgecolors="black",
    linewidths=1.5,
    label="Centroids",
)
plt.xlabel(feat_x)
plt.ylabel(feat_y)
plt.title(f"KMeans Clustering (k={k}) with Centroids")
plt.colorbar(scatter, label="Cluster")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```[cite: 1]

