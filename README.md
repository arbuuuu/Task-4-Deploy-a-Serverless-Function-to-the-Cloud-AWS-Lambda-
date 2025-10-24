# Task-4-Deploy-a-Serverless-Function-to-the-Cloud-AWS-Lambda-
This project demonstrates serverless computing using AWS Lambda, where code runs automatically in response to events (HTTP request) — without managing any servers.

 
## 🧠 Concept

A **serverless function** executes code only when triggered, providing:

* Zero infrastructure management
* Auto-scaling
* Pay-per-use cost model

This task helps understand **Function-as-a-Service (FaaS)** and event-driven architectures.

---

## 🛠️ Tools Used

* **AWS Lambda** (Compute service)
* **Amazon API Gateway** (HTTP trigger)
* **CloudWatch Logs** (Monitoring)
* **VS Code** (for local editing)

---

## 📄 Source Code

### Python Version (`lambda_function.py`)

```python
def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "text/plain"},
        "body": "Hello from my AWS Lambda function!"
    }
```

### Node.js Version (optional)

```javascript
exports.handler = async (event) => {
  return {
    statusCode: 200,
    headers: { "Content-Type": "text/plain" },
    body: "Hello from my AWS Lambda function!"
  };
};
```

---

## 🚀 Deployment Steps (AWS Console)

### 1️⃣ Create Lambda Function

1. Log in to [AWS Console](https://aws.amazon.com/console)
2. Search for **Lambda** → **Create function**
3. Choose:

   * **Author from scratch**
   * Runtime: **Python 3.9** (or Node.js 18.x)
   * Permissions: Create a new role with basic Lambda permissions

### 2️⃣ Add Function Code

* Paste the code above into the **Code editor**.
* Click **Deploy**.

### 3️⃣ Add HTTP Trigger

1. In **Function overview**, click **Add trigger**
2. Select **API Gateway**
3. Choose:

   * Create an API → REST API
   * Security → Open
4. Click **Add**

### 4️⃣ Test Your Function

* Copy the **API Endpoint URL**
* Open it in your browser or Postman
  ✅ Expected Output:

  ```
  Hello from my AWS Lambda function!
  ```

### 5️⃣ (Optional) Add Query Parameter Support

```python
def lambda_handler(event, context):
    name = event.get('queryStringParameters', {}).get('name', 'Guest')
    return {
        'statusCode': 200,
        'body': f'Hello, {name}! Welcome to AWS Lambda.'
    }
```

Test with:

```
https://<api-id>.execute-api.<region>.amazonaws.com/default/hello-world?name=__
```

---

## 🧩 Outcome

After completing this task, you will:

* Understand **Serverless Architecture**
* Learn **trigger-based** function execution
* Deploy cloud code with **zero server management**
* Practice real-world **Function-as-a-Service (FaaS)** workflows

---

 
