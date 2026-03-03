# FoodLink 

### **Connecting Donors to NGOs to Eliminate Food Waste**

**FoodLink** is a comprehensive ecosystem designed to bridge the gap between surplus food providers (Individuals, Restaurants, Institutions) and those in need (NGOs). By utilizing AI-driven assistants and a structured logistics workflow, we ensure that no food goes to waste—whether it is redistributed, repurposed, or composted.

---

## 🚀 Key Features

### **1. AI-Powered Composting Assistant**

* **Interactive Guidance:** Provides a step-by-step conversational interface to help donors convert non-donatable, spoiled food into organic manure.
* **Scientific Waste Balancing:** Offers a "Green/Brown" waste balancing guide to ensure healthy decomposition and nutrient-rich compost.
* **Diversion Tracking:** Automatically logs food diverted from landfills to calculate methane emission reduction.

### **2. Zero-Waste Culinary Assistant (Recipe Guide)**

* **Creative Reuse:** Suggests instant recipes to transform leftover ingredients or surplus dishes into fresh meals via a "Use Yourself" logic.
* **Smart Substitutions:** Provides dynamic dish alternatives based on available stock to ensure zero ingredient wastage before food reaches its expiry.

### **3. Smart Inventory & Logistics**

* **Real-time Matching:** Matches NGOs with donors based on urgency and proximity using a weighted ranking engine.
* **Safety Compliance:** Integrates a mandatory FSSAI-aligned digital checklist to verify food hygiene and storage temperature before a listing goes live.
* **Live ESG Dashboard:** Tracks total meals saved and $CO_2$ reduced, providing transparent data for sustainability reporting.

---

## 🛠️ Tech Stack

| Component | Technology | Technical Reason |
| --- | --- | --- |
| **Backend** | **Node.js & Express** | [Handles asynchronous requests efficiently to manage real-time notifications between donors and NGOs.] |
| **Frontend** | **EJS (Embedded JavaScript)** | [Enables dynamic rendering of donor dashboards and inventory lists based on real-time database state.] |
| **Database** | **PostgreSQL** | [Ensures relational data integrity for complex links between donors, listings, and receiver logs.] |
| **AI Logic** | **Python** | [Used for the underlying logic of the recipe suggestion and composting guides.] |

---

## 📂 Project Structure

```text
├── config/         # Database and environment configurations
├── public/         # Static assets (CSS, Images, Client-side JS)
├── routes/         # Express route handlers for Donors, NGOs, and Admin
├── views/          # EJS templates for the UI layers
├── app.js          # Main entry point of the application
└── fix_ejs.py      # Python utility for template processing/AI logic

```

---

## ⚙️ Getting Started

To run this project locally, follow these steps:

1. **Clone the Repository:**
```bash
git clone https://github.com/Jalwaysontop/FoodLink.git
cd foodlink

```


2. **Install Dependencies:**
```bash
npm install

```


3. **Configure Environment Variables:**
Create a `.env` file based on `env.sample` and fill in your PostgreSQL credentials.
```env
DB_HOST=your_host
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=your_db_name
SECRET_KEY=your_generated_key

```


4. **Start the Server:**
```bash
node app.js

```



---

## 👥 The Team: Runtime Rebels
-Juicy (Team Leader)
-Nehal Thakur
-Pushkar Kumar
-Nimey Khurana
-Nikhil Narayan Upadhyay
-Neeraj Bansal

