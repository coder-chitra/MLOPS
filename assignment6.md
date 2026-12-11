Absolutely! Let's move to **Assignment 6 – Introduction to MLOps with MLflow**.

This one is particularly important because it connects Machine Learning with DevOps. We'll start from zero, understand what MLflow does, install everything on AWS EC2, run experiments, train a machine learning model, and finally see the results in the MLflow web interface.

We'll complete **Set A (mandatory)** from your lab book, page 22.

# **ASSIGNMENT 6: Introduction to MLOps with MLflow**

Set A – Mandatory

## **1. What exactly is the assignment asking?**

Your lab book specifies six tasks:

1. Launch an MLflow Tracking Server and configure the MLflow Tracking Client.
2. Search experiments and view their metadata on the server.
3. Display the default experiment name and lifecycle stage.
4. Create an `apples` experiment with meaningful tags and search using the `project_name` tag.
5. Generate a synthetic dataset for predicting apple sales demand with seasonality and inflation.
6. Use MLflow Tracking to train and log the model.

We'll complete all six tasks in one practical.

## **2. First understand MLOps**

Imagine you are building a Machine Learning model to predict house prices.

You train your model using different parameters:

- Model 1: Linear Regression
- Model 2: Random Forest
- Model 3: Decision Tree

How will you remember:

- Which model performed best?
- Which parameters did you use?
- What was the accuracy or error?
- Which dataset did you use?
- Where did you save your trained model?

If you manage everything manually, it becomes difficult.

This is where MLflow comes in.

**MLflow is an open-source platform used to manage the Machine Learning lifecycle.**

It helps us track experiments, parameters, metrics, models and artifacts.

[MLflow: a better way to track your models](https://images.openai.com/static-rsc-4/nowJxiGEuNVVyfP-4SHGhidkYYX14ZDFvcD2e_cSzI9m_okxGYTQ0CMTNJ30uOh66kzawBid_FuL0eiV3i4lEO3ZOFsv37PiP68jvM1xKHhh6UlqPrVKOVt0vyu_RYZUnkpa0_ZiIdOVYmEJsmg6hQ-86Ber_aUQfXu6p2G8_wo?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/mlflow-better-way-track-your-models-deena-gergis?utm_source=chatgpt.com)

### **Important MLflow concepts**

| Concept         | Meaning                                          |
| --------------- | ------------------------------------------------ |
| Experiment      | Collection of related ML runs                    |
| Run             | One execution of a model-training process        |
| Parameter       | Input value used during training                 |
| Metric          | Model performance measurement                    |
| Artifact        | Saved model, dataset, graph or file              |
| Tracking Server | Central place to store experiment information    |
| Tracking Client | Python interface used to communicate with server |
| Model Registry  | Manages registered model versions                |

### **Understand the architecture**

**Python ML Application**

Train model · Log parameters · Log metrics

**MLflow Tracking Client**

Python MLflow library

**MLflow Tracking Server**

Port 5000 · Experiment management

**SQLite**

Experiment metadata

**Artifacts**

Models and files

**MLflow Web UI**

View experiments and compare runs in browser

For this practical, we'll run the tracking server and Python client on the same EC2 machine. This is easier to configure and avoids unnecessary networking complications.

## **3. What do we need to install?**

We'll use one Ubuntu EC2 instance.

| Requirement          | Purpose                      |
| -------------------- | ---------------------------- |
| Ubuntu 22.04 / 24.04 | Operating system             |
| Python 3             | Run ML code                  |
| pip                  | Install Python packages      |
| Virtual environment  | Isolate project dependencies |
| MLflow               | Track experiments            |
| NumPy                | Generate numerical data      |
| Pandas               | Handle datasets              |
| Scikit-learn         | Train ML model               |
| Matplotlib           | Visualize data               |

**AWS EC2 configuration**

- Instance: t3.small or larger
- RAM: 2 GB minimum; 4 GB recommended
- OS: Ubuntu 22.04 LTS
- Storage: 15–20 GB
- Security group: SSH 22 and TCP 5000 restricted to your IP

You don't need Jenkins or Docker for Assignment 6 Set A.

# **Part 1 – Launch EC2 and install MLflow**

## **Step 1. Launch an EC2 instance**

Open AWS Console → EC2 → Launch Instance.

Select:

- Name: `mlflow-server`
- Ubuntu Server 22.04 LTS
- Instance type: `t3.small`
- Your existing key pair or a new key pair.
- Security group: allow SSH from your IP.

Add another inbound rule:

| Type       | Port | Source |
| ---------- | ---- | ------ |
| Custom TCP | 5000 | My IP  |

Why port 5000?

Because MLflow Tracking Server uses port 5000 by default.

Don't open port 5000 to everyone. We'll access it from your own IP.

## **Step 2. Connect to EC2**

From your Ubuntu terminal or Windows PowerShell:

```
ssh -i mlflow-key.pem ubuntu@YOUR_EC2_PUBLIC_IP
```

Verify Ubuntu:

```
lsb_release -a
```

Check Python:

```
python3 --version
```

If Python is missing:

```
sudo apt update
sudo apt install python3 python3-pip python3-venv -y
```

## **Step 3. Create your project directory**

```
mkdir mlflow-assignment6
cd mlflow-assignment6
```

Create a Python virtual environment:

```
python3 -m venv mlflow-env
```

Activate it:

```
source mlflow-env/bin/activate
```

Your terminal should now look similar to:

```
(mlflow-env) ubuntu@ip-xxx:~/mlflow-assignment6$
```

What is a virtual environment?

Imagine you have two projects:

- Project A requires MLflow version X.
- Project B requires MLflow version Y.

Virtual environments keep their Python dependencies separate so they don't conflict.

## **Step 4. Install the required packages**

First update pip:

```
pip install --upgrade pip
```

Install MLflow:

```
pip install mlflow
```

Install the ML libraries:

```
pip install numpy pandas scikit-learn matplotlib
```

Verify:

```
mlflow --version
```

Also:

```
python -c "import mlflow, sklearn, pandas, numpy; print('All packages installed successfully')"
```

MLflow installed

# **Part 2 – Launch MLflow Tracking Server**

## **Step 5. Understand the Tracking Server**

Think of the Tracking Server as a central storage and management system.

Whenever we train a machine learning model, we send information to this server.

It stores:

- Experiment names
- Parameters
- Metrics
- Model files
- Training information

We will use:

- SQLite for experiment metadata.
- Local storage for model artifacts.

## **Step 6. Start the Tracking Server**

While inside your project directory and with the virtual environment activated, run:

```
mkdir -p mlartifacts
```

Now start the server:

```
mlflow server \
  --host 0.0.0.0 \
  --port 5000 \
  --backend-store-uri sqlite:///mlflow.db \
  --artifacts-destination ./mlartifacts
```

Let's understand each option.

| Option                    | Purpose                                          |
| ------------------------- | ------------------------------------------------ |
| `mlflow server`           | Starts MLflow server                             |
| `--host 0.0.0.0`          | Accepts connections on network interfaces        |
| `--port 5000`             | Server port                                      |
| `--backend-store-uri`     | Where experiment metadata is stored              |
| `sqlite:///mlflow.db`     | SQLite database file                             |
| `--artifacts-destination` | Where model files and other artifacts are stored |

You should see a message indicating that the server is running.

Tracking Server started

**Important:** Keep this terminal running. The server will stop if you close the process.

Open another SSH terminal and connect to the same EC2 instance for the remaining commands.

## **Step 7. Open the MLflow Web UI**

Open your browser:

```
http://YOUR_EC2_PUBLIC_IP:5000
```

You should see the MLflow interface.

[Managing machine learning workflows on CSC's supercomputers - Docs CSC](https://images.openai.com/static-rsc-4/ed-lhN6rqX4AUoCjsEru9bHkCTX8Y_VSJCSjvQ6sKCBBaSjl8ZdFC84cpgpEUooympeXmB4d-47XzZ3TMUcFFFHdicKFD1tOW3DWCAqD2QR1IOXXZmRzL7_bs5BYQqLs-06FZGqshwUO5oYkD1dEJl0T4fr-EUBM96L85f6jVlg?purpose=inline)

[docs.csc.fi](https://docs.csc.fi/support/tutorials/ml-workflows/?utm_source=chatgpt.com)

This is where you will eventually see your experiments and model training results.

If it doesn't open, check:

1. Is the MLflow server running?
2. Is port 5000 allowed from your IP?
3. Are you using the correct EC2 public IP?

# **Part 3 – Configure MLflow Tracking Client**

## **Step 8. What is a Tracking Client?**

We have started the MLflow Tracking Server.

Now we need a way for our Python programs to communicate with it.

That's the job of the MLflow Tracking Client.

For example:

```
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")
```

This tells Python:

> Whenever I log an experiment, send the information to the MLflow server running on port 5000.

## **Step 9. Create your first Python file**

In your second SSH terminal:

```
cd ~/mlflow-assignment6
source mlflow-env/bin/activate
```

Create:

```
nano client.py
```

Paste:

```
import mlflow

# Configure MLflow Tracking Server
mlflow.set_tracking_uri("http://127.0.0.1:5000")

# Display tracking URI
print("Tracking URI:", mlflow.get_tracking_uri())

# Get MLflow client
client = mlflow.MlflowClient()

print("MLflow Tracking Client configured successfully!")
```

Save and execute:

```
python client.py
```

Expected output:

```
Tracking URI: http://127.0.0.1:5000
MLflow Tracking Client configured successfully!
```

Tracking Client configured

# **Part 4 – Search Experiments and View Metadata**

## **Step 10. Understand Experiments**

An experiment is a collection of related machine learning runs.

Imagine you're building an apple sales prediction system.

You might conduct experiments like:

```
MLflow
│
├── Default
│
├── apples
│   ├── Run 1 - Linear Regression
│   ├── Run 2 - Random Forest
│   └── Run 3 - Decision Tree
│
└── house-price-prediction
    ├── Run 1
    └── Run 2
```

Each experiment stores multiple runs.

Each run can store parameters, metrics and artifacts.

## **Step 11. Search all experiments**

Create:

```
nano search_experiments.py
```

Paste:

```
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")

client = mlflow.MlflowClient()

# Search all experiments
experiments = client.search_experiments()

print("\nList of Experiments:\n")

for exp in experiments:
    print("Experiment ID:", exp.experiment_id)
    print("Experiment Name:", exp.name)
    print("Lifecycle Stage:", exp.lifecycle_stage)
    print("Tags:", exp.tags)
    print("-------------------------")
```

Execute:

```
python search_experiments.py
```

You should see an experiment named:

```
Default
```

It is automatically created by MLflow.

The metadata includes:

- Experiment ID
- Experiment name
- Lifecycle stage
- Tags

### **What is lifecycle stage?**

It indicates the state of an experiment.

Common values:

| Stage   | Meaning                         |
| ------- | ------------------------------- |
| active  | Experiment is active            |
| deleted | Experiment is marked as deleted |

In our practical, the default experiment should be active.

Experiment metadata displayed

# **Part 5 – Display Default Experiment Name and Lifecycle Stage**

## **Step 12. Understand the Default Experiment**

Whenever we use MLflow without explicitly selecting another experiment, MLflow uses the Default experiment.

Its ID is generally `0`.

Create:

```
nano default_experiment.py
```

Paste:

```
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")

client = mlflow.MlflowClient()

# Get default experiment
experiment = client.get_experiment("0")

print("Default Experiment Name:", experiment.name)

print("Experiment ID:", experiment.experiment_id)

print("Lifecycle Stage:", experiment.lifecycle_stage)
```

Run:

```
python default_experiment.py
```

Expected output:

```
Default Experiment Name: Default
Experiment ID: 0
Lifecycle Stage: active
```

That's task 3 completed.

# **Part 6 – Create Apples Experiment with Tags**

## **Step 13. Understand Experiment Tags**

What are tags?

Tags are additional labels or metadata that help us identify and organize experiments.

For example:

```
Experiment Name: apples

Tags:
    project_name = apple-sales-demand
    algorithm = Linear Regression
    environment = development
    owner = student
```

Tags help us search experiments easily.

Your lab book specifically asks us to search using the `project_name` tag key.

## **Step 14. Create the apples experiment**

Create:

```
nano create_experiment.py
```

Paste:

```
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")

client = mlflow.MlflowClient()

# Define experiment tags
tags = {
    "project_name": "apple-sales-demand",
    "algorithm": "Linear Regression",
    "environment": "development",
    "owner": "student"
}

# Create experiment
experiment_id = client.create_experiment(
    name="apples",
    tags=tags
)

print("Experiment created successfully!")
print("Experiment ID:", experiment_id)
```

Run:

```
python create_experiment.py
```

Expected:

```
Experiment created successfully!
Experiment ID: 1
```

The actual ID may differ if you already created other experiments.

## **Step 15. Search experiments using project_name**

Now we need to demonstrate the search functionality.

Create:

```
nano search_apples.py
```

Paste:

```
import mlflow

mlflow.set_tracking_uri("http://127.0.0.1:5000")

client = mlflow.MlflowClient()

# Search by project_name tag
experiments = client.search_experiments(
    filter_string="tags.project_name = 'apple-sales-demand'"
)

print("\nMatching Experiments:\n")

for exp in experiments:
    print("Experiment Name:", exp.name)
    print("Experiment ID:", exp.experiment_id)
    print("Tags:", exp.tags)
```

Execute:

```
python search_apples.py
```

Expected:

```
Matching Experiments:

Experiment Name: apples
Experiment ID: 1
Tags: {...}
```

### **Understand this important line**

```
filter_string="tags.project_name = 'apple-sales-demand'"
```

It means:

> Search for experiments whose project_name tag is equal to apple-sales-demand.

Now refresh your MLflow browser interface.

You should see the `apples` experiment.

[MLflow - Configuration and Quick Start - MeluXina User Documentation](https://images.openai.com/static-rsc-4/veh6g-4Z0Qzp3uYwlqlYJsNL710Sk5lpJEAvzG8k6WQssb3_-zvIWyJpSGUGsb3lo3TiANiK2ALx1hU4UBOTwoG15y3t1s1cLRzHU6PnJAmgsuSZzPRHcIJSVs5N3hGFHu1TIn_tj0S17zc7i1hboFuNX5dlgeo3LaWktWrnXiw?purpose=inline)

[docs.lxp.lu](https://docs.lxp.lu/howto/mlflow_server/?utm_source=chatgpt.com)

Apples experiment created and searched

# **Part 7 – Generate Synthetic Apple Sales Dataset**

This is the most interesting part!

## **Step 16. Understand what we are predicting**

Our objective is to predict apple sales demand.

But we don't have an actual apple sales dataset.

So we'll generate our own artificial dataset.

This is called a **synthetic dataset**.

We'll generate 60 months of sales information.

Our dataset will include:

| Feature         | Meaning                          |
| --------------- | -------------------------------- |
| Month           | Month number                     |
| Month index     | Sequential month number          |
| Seasonality     | Seasonal variations              |
| Inflation index | Increasing price level over time |
| Demand          | Number of apples demanded        |

### **What is seasonality?**

Apple demand may change during different months.

For example:

- Some months have higher demand.
- Some months have lower demand.

This repeating pattern is called seasonality.

### **What is inflation?**

Inflation means the general price level increases over time.

For our synthetic example, we'll simulate inflation increasing by 4% annually.

Our model will use seasonality and inflation information to predict demand.

## **Step 17. Generate the dataset**

Create:

```
nano generate_data.py
```

Paste:

```
import numpy as np
import pandas as pd

# Generate reproducible random data
np.random.seed(42)

# Generate 60 months
months = np.arange(1, 61)

# Calculate seasonality
seasonality = np.sin(2 * np.pi * months / 12)

# Calculate annual inflation index
inflation = (1 + 0.04 / 12) ** months

# Generate apple demand
noise = np.random.normal(0, 25, 60)

demand = (
    1000
    + 150 * seasonality
    + 5 * months
    - 1000 * (inflation - 1)
    + noise
)

# Create dataset
data = pd.DataFrame({
    "month": months,
    "seasonality": seasonality,
    "inflation": inflation,
    "demand": demand
})

# Save dataset
data.to_csv("apple_sales_data.csv", index=False)

print("Apple Sales Dataset Generated!")
print(data.head())

print("\nDataset Shape:", data.shape)
```

Execute:

```
python generate_data.py
```

Expected output:

```
Apple Sales Dataset Generated!

   month  seasonality  inflation  demand
0      1       ...
1      2       ...
2      3       ...
3      4       ...
4      5       ...

Dataset Shape: (60, 4)
```

Your actual numerical values will be calculated by Python.

### **What did we accomplish?**

We generated:

- 60 records.
- 4 columns.
- Seasonal variations.
- Inflation trends.
- Artificial apple demand values.

Check your file:

```
ls
```

You should see:

```
apple_sales_data.csv
```

Synthetic dataset generated

# **Part 8 – Train Model and Track Using MLflow**

## **Step 18. Understand Machine Learning training**

Now we have our dataset.

We need to train a model to predict apple demand.

We'll use **Linear Regression** from Scikit-learn.

Linear Regression is a supervised machine learning algorithm that learns the relationship between input features and an output value.

Our inputs:

- Month
- Seasonality
- Inflation

Our output:

\- Apple demand

The model learns from historical records and predicts demand for unseen records.

## **Step 19. Create the training script**

Create:

```
nano train_model.py
```

Paste this complete code:

```
import pandas as pd
import mlflow
import mlflow.sklearn

from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Configure MLflow
mlflow.set_tracking_uri("http://127.0.0.1:5000")

# Select apples experiment
mlflow.set_experiment("apples")

# Load dataset
data = pd.read_csv("apple_sales_data.csv")

# Input features
X = data[["month", "seasonality", "inflation"]]

# Target variable
y = data["demand"]

# Split data chronologically
X_train = X.iloc[:48]
X_test = X.iloc[48:]

y_train = y.iloc[:48]
y_test = y.iloc[48:]

# Start MLflow run
with mlflow.start_run(run_name="apple-demand-linear-regression"):

    # Define model
    model = LinearRegression()

    # Train model
    model.fit(X_train, y_train)

    # Predict
    predictions = model.predict(X_test)

    # Calculate metrics
    rmse = mean_squared_error(y_test, predictions) ** 0.5
    r2 = r2_score(y_test, predictions)

    # Log parameters
    mlflow.log_param("model", "Linear Regression")
    mlflow.log_param("training_records", len(X_train))
    mlflow.log_param("testing_records", len(X_test))
    mlflow.log_param("features", "month,seasonality,inflation")

    # Log metrics
    mlflow.log_metric("RMSE", rmse)
    mlflow.log_metric("R2_Score", r2)

    # Log dataset as artifact
    mlflow.log_artifact("apple_sales_data.csv")

    # Log trained model
    mlflow.sklearn.log_model(
        sk_model=model,
        artifact_path="apple-demand-model"
    )

    print("Model training completed!")
    print("RMSE:", rmse)
    print("R2 Score:", r2)

print("Experiment logged successfully in MLflow!")
```

## **Step 20. Understand the important code**

Let's understand what we did.

**1. Select the experiment**

```
mlflow.set_experiment("apples")
```

All subsequent runs will be associated with the apples experiment.

**2. Load dataset**

```
data = pd.read_csv("apple_sales_data.csv")
```

Loads the synthetic dataset.

**3. Separate features and target**

```
X = data[["month", "seasonality", "inflation"]]
y = data["demand"]
```

`X` contains inputs and `y` contains the value we want to predict.

**4. Train the model**

```
model.fit(X_train, y_train)
```

The algorithm learns the relationship between the input features and demand.

**5. Generate predictions**

```
predictions = model.predict(X_test)
```

Predicts apple demand for test records.

**6. Calculate metrics**

```
rmse = mean_squared_error(y_test, predictions) ** 0.5
```

RMSE measures prediction error. Lower is generally better.

```
r2 = r2_score(y_test, predictions)
```

R² measures how well the model explains variations in the target variable. A value closer to 1 generally indicates a better fit.

**7. Log parameters**

```
mlflow.log_param("model", "Linear Regression")
```

Stores information about model configuration.

**8. Log metrics**

```
mlflow.log_metric("RMSE", rmse)
```

Stores model performance.

**9. Log artifacts**

```
mlflow.log_artifact("apple_sales_data.csv")
```

Uploads our dataset as an experiment artifact.

**10. Log model**

```
mlflow.sklearn.log_model(
    sk_model=model,
    artifact_path="apple-demand-model"
)
```

Saves the trained machine learning model in MLflow.

Note: Newer MLflow versions may show a deprecation warning for `artifact_path`; it is still supported by many versions. The warning does not necessarily mean the model logging failed.

## **Step 21. Execute the training script**

Run:

```
python train_model.py
```

Expected output will look similar to:

```
Model training completed!
RMSE: 25.XX
R2 Score: 0.XX

Experiment logged successfully in MLflow!
```

Your actual results may vary depending on the generated data and training.

Model trained and logged

# **Part 9 – Verify Everything in MLflow Web UI**

## **Step 22. Open MLflow in your browser**

Open:

```
http://YOUR_EC2_PUBLIC_IP:5000
```

Click the **apples** experiment.

You should see your training run:

```
apple-demand-linear-regression
```

Click the run to view its details.

[MLflow Tracking Quickstart | MLflow AI Platform](https://images.openai.com/static-rsc-4/Ts1h1lm7OGhsKRK6w5IEAeyKK4sBQkpaPz_wCAY8-aJ05-d8Ji6adwjoLkHf6pVodDLI64tmyrhCBWi5GXXVH-VWT7Gu9qj-jKQNzBRD_pj1Q-0J5tR78IsJH9tkEWQeqiLbmDJ5B07G5lcUr5b1FMKg8AZ1Vjwjhpxu17UF0Sc?purpose=inline)

### **What should you see?**

**Experiment: apples**

Run name

**apple-demand-linear-regression**

**Parameters**

| Parameter        | Value                         |
| ---------------- | ----------------------------- |
| model            | Linear Regression             |
| training_records | 48                            |
| testing_records  | 12                            |
| features         | month, seasonality, inflation |

**Metrics**

- RMSE
- R2_Score

**Artifacts**

- apple_sales_data.csv
- apple-demand-model/

This proves that MLflow successfully tracked our model training.

## **Step 23. Compare your experiment runs**

Try executing your training script again:

```
python train_model.py
```

Go back to the MLflow UI and refresh.

You'll now have two runs under the same apples experiment.

Why?

Because every execution of:

```
with mlflow.start_run():
```

creates a new MLflow run unless you explicitly resume an existing run.

This is one of the biggest advantages of MLflow: you can compare multiple model-training experiments.
