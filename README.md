# EXNO-5-DS-DATA VISUALIZATION USING MATPLOT LIBRARY

# Aim:
  To Perform Data Visualization using matplot python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
 Include the necessary coding and corresponding screenshots
```
# Step 1: Include the necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset
df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing data
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

```

<img width="942" height="593" alt="image" src="https://github.com/user-attachments/assets/9d5c6eae-3ee8-4130-9d0f-912bb6e86f79" />

```
# Step 4: Countplot - Categorical Feature Visualization
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, hue='sex', palette='pastel', legend=False)
plt.title("Passenger Count by Gender")
plt.show()
```

<img width="570" height="344" alt="image" src="https://github.com/user-
attachments/assets/339333f1-35ac-4093-8ad0-ba4537407d5a" />

```

# Countplot - Survival vs Class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='class', data=df, palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title="Class")
plt.show()

```

<img width="540" height="337" alt="image" src="https://github.com/user-attachments/assets/78c0589a-7e90-45bb-b4da-e16c145d457a" />

```

# Step 5: Histogram - Continuous Data Distribution
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

```

<img width="549" height="343" alt="image" src="https://github.com/user-attachments/assets/5e66c875-d217-4113-a514-5481d82473c2" />

```
# Step 6: Boxplot - Outlier Detection and Comparison
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, hue='pclass', palette='muted', legend=False)
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

```

<img width="526" height="342" alt="image" src="https://github.com/user-attachments/assets/671a9429-fd50-4eb2-963d-42fa6a8a46a4" />

```

# Step 7: Pairplot - Multiple Feature Interactions
sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

```

<img width="585" height="514" alt="image" src="https://github.com/user-attachments/assets/21e0c8f8-d455-4442-bf96-688599eef8da" />

```

# Step 8: Correlation Heatmap - Numeric Feature Correlation
plt.figure(figsize=(10, 7))

```

<img width="178" height="37" alt="image" src="https://github.com/user-attachments/assets/bb48e2b9-7111-46ae-9844-99ace32722ce" />

```

# Select only numerical columns
corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()

```

<img width="370" height="303" alt="image" src="https://github.com/user-attachments/assets/f2a3d4c3-899b-4548-9ae0-842f3567e8b7" />

# Result:
 Include your result here
