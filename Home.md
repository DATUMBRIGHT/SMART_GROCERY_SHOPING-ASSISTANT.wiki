Welcome to the AI_Shopping_Assistant wiki
<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"Smart Grocery App Wiki</h1>

<p align="center">
  <img src="https://github.com/DATUMBRIGHT/SMART_GROCERY_SHOPING-ASSISTANT/blob/main/docs/Screenshot%202025-05-05%20at%2012.05.43%E2%80%AFAM.png?raw=True" alt="System Architecture" width="600">
</p>




<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Welcome to the Grocery Management System Wiki. This central documentation resource provides comprehensive information about our application's architecture, components, and usage guidelines.</p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Table of Contents</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#system-overview">System Overview</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#architecture">Architecture</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#components">Components</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#installation">Installation</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#configuration">Configuration</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#usage-guide">Usage Guide</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#api-documentation">API Documentation</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#development-guide">Development Guide</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#faq">FAQ</a></li><li><a href="https://claude.ai/chat/00c1ac95-a459-48f0-b453-e2ada8f7243a#troubleshooting">Troubleshooting</a></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">System Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The Grocery Management System is an integrated application designed to streamline receipt processing, stock management, and intelligent querying using AI technologies. The system allows users to upload receipts and stock images, automatically extracts item information, stores it in a database, and provides a chatbot interface for intelligent querying of the stored data.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Key Features</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Receipt Processing</strong>: Upload and automatic extraction of items from receipts</li><li><strong>Stock Management</strong>: Track stock items through image uploads</li><li><strong>Intelligent Querying</strong>: Natural language interface for inventory questions</li><li><strong>RAG-Powered Responses</strong>: Retrieval Augmented Generation for accurate answers</li><li><strong>Persistent Storage</strong>: Database and file storage solutions for all data</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Technologies Used</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Backend</strong>: Python with Flask framework</li><li><strong>Database</strong>: MySQL</li><li><strong>AI Processing</strong>:<ul><li>Gemini AI for image analysis</li><li>RAG (Retrieval Augmented Generation)</li><li>DeepSeek LLM for response generation</li></ul></li><li><strong>Frontend</strong>: HTML, CSS with responsive design</li><li><strong>Session Management</strong>: Flask session with periodic cleanup</li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Architecture</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Our system follows a modular architecture built around specialized agents that handle different aspects of the workflow.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Project OverView % Architecture </h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">

<p align="center">
  <img src="https://github.com/DATUMBRIGHT/SMART_GROCERY_SHOPING-ASSISTANT/blob/main/docs/system_architecture.png?raw=True" alt="System Architecture" width="600">
</p>


<p align="center">
  <img src="https://github.com/DATUMBRIGHT/SMART_GROCERY_SHOPING-ASSISTANT/blob/main/docs/Screenshot%202025-05-12%20at%201.19.03%E2%80%AFAM.png?raw=True" alt="System Architecture" width="600">
</p>


Agent Interactions</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The system consists of three primary agents:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><strong>Receipt Processor Agent</strong>:</p><ul><li>Handles receipt image uploads</li><li>Communicates with Gemini AI for item extraction</li><li>Saves extracted items to database</li><li>Manages receipt image storage</li></ul></li><li><p><strong>Stock Processor Agent</strong>:</p><ul><li>Processes stock image uploads</li><li>Uses Gemini AI for item information extraction</li><li>Saves stock items to database</li><li>Handles stock image storage</li></ul></li><li><p><strong>Stock Analyzer Agent</strong>:</p><ul><li>Functions as the intelligence layer</li><li>Retrieves relevant data from database when queried</li><li>Implements RAG to gather context</li><li>Communicates with DeepSeek LLM to generate answers</li><li>Returns comprehensive responses to user queries</li></ul></li></ol>

= ✅ System Data Flow Overview =
<h2>1. User Onboarding & Info Collection</h2>
<ul>
  <li>User signs up with:
    <ul>
      <li>Name</li>
      <li>Username</li>
      <li>Health information (e.g., gluten-free, allergies)</li>
    </ul>
  </li>
</ul>

<h2>2. Image Upload</h2>
<ul>
  <li>User uploads:
    <ul>
      <li>Receipt images</li>
      <li>Stock images</li>
    </ul>
  </li>
</ul>

<h2>3. Image Processing Agents</h2>
<ul>
  <li>Images are handled by dedicated agents:
    <ul>
      <li>Receipt Agent</li>
      <li>Stock Agent</li>
    </ul>
  </li>
</ul>

<h2>4. Gemini AI – Item Extraction</h2>
<ul>
  <li>Extracts:
    <ul>
      <li>Product names</li>
      <li>Quantities</li>
      <li>Expiration dates</li>
      <li>Nutritional details</li>
    </ul>
  </li>
</ul>

<h2>5. Data Storage</h2>
<ul>
  <li>Structured item data → <b>Database</b></li>
  <li>Uploaded images → <b>Cloud Storage</b></li>
</ul>

<h2>6. User Query (Chat Interface)</h2>
<ul>
  <li>Users ask questions like:
    <ul>
      <li>"What gluten-free items do I have left?"</li>
      <li>"What is about to expire?"</li>
      <li>"What did I buy last month?"</li>
    </ul>
  </li>
</ul>

<h2>7. Stock Analyzer Agent</h2>
<ul>
  <li>Retrieves:
    <ul>
      <li>Inventory details</li>
      <li>User preferences</li>
      <li>Image-based item history</li>
    </ul>
  </li>
</ul>

<h2>8. RAG (Retrieval-Augmented Generation)</h2>
<ul>
  <li>Enriches queries using:
    <ul>
      <li>User history</li>
      <li>Database context</li>
      <li>Prior interactions</li>
    </ul>
  </li>
</ul>

<h2>9. DeepSeek LLM Response Generation</h2>
<ul>
  <li>Provides:
    <ul>
      <li>Personalized</li>
      <li>Context-aware</li>
      <li>Evidence-based answers</li>
    </ul>
  </li>
</ul>

<h2>10. Response Delivery</h2>
<ul>
  <li>Final output is:
    <ul>
      <li>Displayed in chat interface</li>
      <li>Tailored based on receipts, stock, and health info</li>
    </ul>
  </li>
</ul>

<h2>11. Context Retention</h2>
<ul>
  <li>Stores:
    <ul>
      <li>Historical queries</li>
      <li>Previous LLM responses</li>
    </ul>
  </li>
</ul>

<h2>12. Analytics Dashboard (<code>/dashboard</code> Route)</h2>
<ul>
  <li>Displays:
    <ul>
      <li>Stock levels</li>
      <li>Health-aligned consumption</li>
      <li>Query analytics</li>
      <li>Purchase trends</li>
    </ul>
  </li>
</ul>

<h2>13. Email Scheduler</h2>
<ul>
  <li>Sends periodic alerts for:
    <ul>
      <li>Low-stock items</li>
      <li>Expiring products</li>
    </ul>
  </li>
</ul>


## 📦 Database Schema

### `users`

| Column        | Type         | Description                  |
| ------------- | ------------ | ---------------------------- |
| `id`          | INT, PK, AI  | Unique user ID               |
| `username`    | VARCHAR(255) | Unique username              |
| `email`       | VARCHAR(255) | Unique email                 |
| `password`    | VARCHAR(255) | Hashed user password         |
| `age`         | INT          | User's age                   |
| `first_name`  | VARCHAR(30)  | First name                   |
| `last_name`   | VARCHAR(30)  | Last name                    |
| `vegetarian`  | BOOLEAN      | Dietary preference           |
| `vegan`       | BOOLEAN      | Dietary preference           |
| `gluten_free` | BOOLEAN      | Gluten-free flag             |
| `allergies`   | TEXT         | Allergy information          |
| `extra_info`  | TEXT         | Any additional user notes    |
| `created_at`  | TIMESTAMP    | Record creation time         |
| `updated_at`  | TIMESTAMP    | Auto-updates on modification |

---

### `all_receipts`

| Column         | Type            | Description                      |
| -------------- | --------------- | -------------------------------- |
| `id`           | INT, PK, AI     | Unique receipt ID                |
| `total_items`  | INT             | Total number of items in receipt |
| `total_amount` | DECIMAL(10,2)   | Total amount spent               |
| `user_id`      | INT, FK → users | User who owns this receipt       |
| `created_at`   | TIMESTAMP       | When the receipt was added       |

---

### `receipts`

| Column            | Type                    | Description        |
| ----------------- | ----------------------- | ------------------ |
| `id`              | INT, PK, AI             | Unique item entry  |
| `name`            | TEXT                    | Name of item       |
| `quantity`        | INT                     | Quantity purchased |
| `weight`          | DOUBLE                  | Weight of item     |
| `category`        | TEXT                    | Item category      |
| `price`           | DOUBLE                  | Price of item      |
| `purchase_date`   | DATE                    | Date of purchase   |
| `expiration_date` | DATE                    | Expiration date    |
| `user_id`         | INT, FK → users         | Associated user    |
| `receipt_id`      | INT, FK → all\_receipts | Associated receipt |

---

### `all_stock`

| Column        | Type            | Description                  |
| ------------- | --------------- | ---------------------------- |
| `id`          | INT, PK, AI     | Unique stock group ID        |
| `total_items` | INT             | Number of total stock items  |
| `user_id`     | INT, FK → users | Owner of the stock entry     |
| `created_at`  | TIMESTAMP       | Timestamp of record creation |

---

### `stock`

| Column       | Type                 | Description                   |
| ------------ | -------------------- | ----------------------------- |
| `id`         | INT, PK, AI          | Unique stock item ID          |
| `name`       | TEXT                 | Name of the stock item        |
| `quantity`   | INT                  | Quantity available            |
| `weight`     | DOUBLE               | Weight per item               |
| `category`   | TEXT                 | Category of item              |
| `shelf_life` | INT                  | Shelf life in days            |
| `user_id`    | INT, FK → users      | Owner of the stock            |
| `stock_id`   | INT, FK → all\_stock | Reference to all\_stock group |
| `created_at` | TIMESTAMP            | Creation timestamp            |

---

### `stock_images`

| Column       | Type                 | Description                  |
| ------------ | -------------------- | ---------------------------- |
| `id`         | INT, PK, AI          | Unique image record          |
| `image_path` | TEXT                 | File path to the stock image |
| `user_id`    | INT, FK → users      | Uploader of the image        |
| `stock_id`   | INT, FK → all\_stock | Associated stock group       |
| `created_at` | TIMESTAMP            | Upload time                  |



<h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Prerequisites</h3><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Python 3.8+</li><li>MySQL 8.0+</li><li>pip (Python package manager)</li><li>



Virtual environment tool (recommended)</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Step-by-Step Installation</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><p><strong>Clone the repository</strong></p><pre><code class="language-bash">git clone https://github.com/username/grocery-system.git
cd grocery-system
</code></pre></li><li><p><strong>Create and activate virtual environment</strong></p><pre><code class="language-bash">python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
</code></pre></li><li><p><strong>Install dependencies</strong></p><pre><code class="language-bash">pip install -r requirements.txt
</code></pre></li><li><p><strong>Set up MySQL database</strong></p><pre><code class="language-bash">mysql -u root -p
</code></pre><p>In MySQL console:</p><pre><code class="language-sql">CREATE DATABASE grocery_system;
CREATE USER 'grocery_user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON grocery_system.* TO 'grocery_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
</code></pre></li><li><p><strong>Initialize database tables</strong></p><pre><code class="language-bash">python init_db.py
</code></pre></li><li><p><strong>Configure environment variables</strong><span class="Apple-converted-space"> </span>Create a .env file with the following:</p><pre><code>FLASK_APP=app.py
FLASK_ENV=development
SECRET_KEY=your_secret_key
DB_USER=grocery_user
DB_PASSWORD=password
DB_NAME=grocery_system
GEMINI_API_KEY=your_gemini_api_key
DEEPSEEK_API_KEY=your_deepseek_api_key
</code></pre></li><li><p><strong>Run the application</strong></p><pre><code class="language-bash">flask run
</code></pre></li><li><p><strong>Access the application</strong><span class="Apple-converted-space"> </span>Open your browser and navigate to http://localhost:5000</p></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Configuration</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Environment Variables</h3>
Variable | Description | Default
-- | -- | --
FLASK_APP | Application entry point | app.py
FLASK_ENV | Environment (development/production) | development
SECRET_KEY | Secret key for session encryption | None (required)
DB_USER | Database username | grocery_user
DB_PASSWORD | Database password | None (required)
DB_NAME | Database name | grocery_system
GEMINI_API_KEY | Google Gemini AI API key | None (required)
DEEPSEEK_API_KEY | DeepSeek LLM API key | None (required)
UPLOAD_FOLDER | Path for uploaded files | uploads/
SESSION_TIMEOUT | Session timeout in minutes | 30
CLEANUP_INTERVAL | Cleanup interval in minutes | 10

<h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Application Configuration</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The application settings can be modified in<span class="Apple-converted-space"> </span><code>config.py</code>:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">class Config:
    SECRET_KEY = os.environ.get('SECRET_KEY', 'dev_key')
    UPLOAD_FOLDER = os.environ.get('UPLOAD_FOLDER', 'uploads/')
    SESSION_TIMEOUT = int(os.environ.get('SESSION_TIMEOUT', 30))
    CLEANUP_INTERVAL = int(os.environ.get('CLEANUP_INTERVAL', 10))
    ALLOWED_EXTENSIONS = ['.jpg', '.jpeg', '.png', '.pdf']
    MAX_CONTENT_LENGTH = 16 * 1024 * 1024  # 16MB max upload
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Usage Guide</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Receipt Processing</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Navigate to the Receipt Scanner page</li><li>Click "Choose File" and select a receipt image</li><li>Click "Upload Receipt"</li><li>The system will process the image and display extracted items</li><li>Review the items extracted from your receipt</li></ol><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Stock Management</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Navigate to the Stock Management page</li><li>Click "Choose File" and select a stock image</li><li>Click "Upload Stock Image"</li><li>The system will process the image and add items to your inventory</li><li>To remove items, select them and click "Delete Selected Items"</li></ol><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Using the Chatbot</h3><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Navigate to the Chat interface</li><li>Type a question about your inventory or receipts</li><li>Examples of questions:<ul><li>"What items do I have in my pantry?"</li><li>"When did I last buy milk?"</li><li>"Which items are about to expire?"</li><li>"How much did I spend on vegetables last week?"</li></ul></li><li>The system will analyze your question, retrieve relevant information, and provide a detailed answer</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">API Documentation</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Public Endpoints</h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Receipt Management</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Upload Receipt</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/upload/receipt</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>POST</code></li><li><strong>Form Data</strong>:<ul><li><code>receipt_image</code>: Image file</li></ul></li><li><strong>Response</strong>: Renders receipt.html with processed items</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Serve Image</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/uploads/&lt;filename&gt;</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>GET</code></li><li><strong>Response</strong>: Image file</li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Stock Management</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Get Stock Page</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/stock</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>GET</code></li><li><strong>Response</strong>: Renders stock.html with all stock items</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Upload Stock Image</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/upload/stock</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>POST</code></li><li><strong>Form Data</strong>:<ul><li><code>stock_image</code>: Image file</li></ul></li><li><strong>Response</strong>: Renders stock.html with processed items</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Delete Stock Items</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/stock/delete</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>POST</code></li><li><strong>Form Data</strong>:<ul><li><code>item_ids</code>: List of item IDs to delete</li></ul></li><li><strong>Response</strong>: Redirects to stock page</li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Chat Interface</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Chat Query</strong></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>URL</strong>:<span class="Apple-converted-space"> </span><code>/chat</code></li><li><strong>Method</strong>:<span class="Apple-converted-space"> </span><code>POST</code></li><li><strong>JSON Data</strong>:<ul><li><code>query</code>: User question</li></ul></li><li><strong>Response</strong>: JSON containing answer</li></ul><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Internal API</h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Receipt Processor Agent</h4><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">def process_receipt(image_path):
    """
    Process receipt image and extract items
    
    Args:
        image_path (str): Path to receipt image
        
    Returns:
        list: Extracted receipt items
    """
</code></pre><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Stock Processor Agent</h4><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">def process_stock_image(image_path):
    """
    Process stock image and extract items
    
    Args:
        image_path (str): Path to stock image
        
    Returns:
        list: Extracted stock items
    """
</code></pre><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Stock Analyzer Agent</h4><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python">def query(question):
    """
    Process user question and generate response
    
    Args:
        question (str): User question
        
    Returns:
        str: Response to user question
    """
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Development Guide</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Project Structure</h3><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>grocery-system/
├── app.py                 # Main application entry point
├── config.py              # Configuration settings
├── init_db.py             # Database initialization script
├── requirements.txt       # Python dependencies
├── static/                # Static assets
│   ├── css/               # Stylesheets
│   ├── js/                # JavaScript files
│   └── images/            # Static images
├── templates/             # HTML templates
│   ├── base.html          # Base template
│   ├── receipt.html       # Receipt page template
│   ├── stock.html         # Stock page template
│   └── chat.html          # Chat interface template
├── uploads/               # Uploaded images storage
├── agents/                # Agent modules
│   ├── __init__.py        # Package initialization
│   ├── receipt_agent.py   # Receipt processor agent
│   ├── stock_agent.py     # Stock processor agent
│   └── analyzer_agent.py  # Stock analyzer agent
└── utils/                 # Utility functions
    ├── __init__.py        # Package initialization
    ├── db.py              # Database utilities
    ├── cleanup.py         # Cleanup scheduler
    └── ai_helpers.py      # AI integration helpers
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Adding New Features</h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Creating a New Agent</h4><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Add a new Python file in the<span class="Apple-converted-space"> </span><code>agents/</code><span class="Apple-converted-space"> </span>directory</li><li>Implement the agent class with necessary methods</li><li>Update<span class="Apple-converted-space"> </span><code>agents/__init__.py</code><span class="Apple-converted-space"> </span>to expose the new agent</li><li>Register any new routes in<span class="Apple-converted-space"> </span><code>app.py</code></li></ol><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Example:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python"># agents/new_agent.py
class NewAgent:
    def __init__(self, db_connection):
        self.db = db_connection
        
    def process_data(self, data):
        # Implementation
        pass
        
# In app.py
from agents.new_agent import NewAgent
new_agent = NewAgent(db_connection)

@app.route('/new_feature')
def new_feature():
    # Use new_agent
    pass
</code></pre><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Adding New Database Tables</h4><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Update schema definition in<span class="Apple-converted-space"> </span><code>init_db.py</code></li><li>Create migration if needed</li><li>Update relevant agents to use the new tables</li></ol><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Example:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-python"># In init_db.py
cursor.execute('''
CREATE TABLE IF NOT EXISTS new_table (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    session_id VARCHAR(255) NOT NULL,
    FOREIGN KEY (session_id) REFERENCES sessions(session_id)
)
''')
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Testing</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Run tests using pytest:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">pytest tests/
</code></pre><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Code Style</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This project follows PEP 8 style guidelines. Run linting with:</p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code class="language-bash">flake8 .
</code></pre><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">FAQ</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">General Questions</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Q: How does the system handle different receipt formats?</strong><span class="Apple-converted-space"> </span>A: The system uses Gemini AI which has been trained on diverse receipt formats. It can extract information from standard store receipts, handwritten receipts, and digital receipts with high accuracy.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Q: Can I use this system for commercial purposes?</strong><span class="Apple-converted-space"> </span>A: The system is released under [LICENSE]. Please check the license file for details on commercial usage.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Technical Questions</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Q: What image formats are supported?</strong><span class="Apple-converted-space"> </span>A: Currently supported formats are JPEG (.jpg, .jpeg), PNG (.png), and PDF (.pdf).</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Q: How is my data stored?</strong><span class="Apple-converted-space"> </span>A: Your data is stored in a MySQL database running on your own server. Images are stored in the file system. All data is tied to your session and will be cleaned up after the session expires.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Q: Is my data sent to external services?</strong><span class="Apple-converted-space"> </span>A: Receipt and stock images are processed by Google's Gemini AI. Text queries are processed by DeepSeek LLM. No data is permanently stored on these external services.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Troubleshooting</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Common Issues</h3><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Installation Problems</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Issue</strong>:<span class="Apple-converted-space"> </span><code>ModuleNotFoundError</code><span class="Apple-converted-space"> </span>when running the application<span class="Apple-converted-space"> </span><strong>Solution</strong>: Ensure you've activated the virtual environment and installed all dependencies with<span class="Apple-converted-space"> </span><code>pip install -r requirements.txt</code></p><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Receipt Processing Issues</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Issue</strong>: Receipt items not being extracted correctly<span class="Apple-converted-space"> </span><strong>Solution</strong>:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Ensure image is clear and well-lit</li><li>Try a different image format</li><li>Check Gemini API key is valid</li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Database Connection Issues</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Issue</strong>: Database connection errors<span class="Apple-converted-space"> </span><strong>Solution</strong>:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Verify MySQL service is running</li><li>Check database credentials in .env file</li><li>Ensure database and tables are created properly</li></ul><h4 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Image Upload Issues</h4><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Issue</strong>: "File too large" error<span class="Apple-converted-space"> </span><strong>Solution</strong>: Check that your image is under the 16MB limit. Resize if necessary.</p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Getting Support</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">If you encounter issues not covered here, please:</p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Check the GitHub Issues page for similar problems</li><li>Open a new issue with detailed information about your problem</li><li>Include system information and any error messages</li><li>For urgent support, contact [support email]</li></ol>


