# Student_Ecommerce_KNN-KMeans
E-commerce customers in Google Colab: KNN classification + K-Means clustering on fictional spending data. Supervised vs unsupervised 
# E-commerce Customers — KNN & K-Means

Google Colab exercise: classify customers with KNN (supervised) and discover groups with K-Means (unsupervised) on 300 fictional customers.

## Dataset

- **File:** `ecommerce_customers_student.csv` — 300 customers
- **Features (5):** `fruit_spend_eur`, `snacks_spend_eur`, `drinks_spend_eur`, `cleaning_spend_eur`, `visits_per_month`
- **Label (KNN only):** `customer_type`
- **Not features:** `customer_id` (ID only), `favorite_product` (text / recommendation discussion only)

## What it does

1. Load + explore
2. Prepare X (5 numeric) / y (`customer_type`)
3. KNN: 75/25 split, `StandardScaler` fit on train only, `KNeighborsClassifier(n_neighbors=5)`, accuracy + confusion matrix
4. K-Means: `KMeans(n_clusters=3, random_state=42, n_init=10)`, inertia + silhouette, group averages per cluster
5. Optional: Compare K=2,3,4 + NearestNeighbors recommendation

## Key ideas

- **KNN K** = number of neighbours voting. **K-Means K** = number of clusters.
- **Scale for distance:** KNN and K-Means both use distance, so scaling matters. Fit scaler on train only for KNN.
- **Cluster IDs are arbitrary:** 0/1/2 are not real category names.
- **Metrics:** KNN → accuracy / confusion matrix. K-Means → inertia + silhouette. Accuracy doesn't apply to clustering.

## How to run in Colab

1. Click Open in Colab
2. Upload `ecommerce_customers_student.csv` (Files → Upload)
3. Runtime → Run all
