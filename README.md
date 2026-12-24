# **EV Hub – AI-Powered Electric Vehicle Platform**

EV Hub is a full-stack electric vehicle discovery and recommendation website. It allows users to browse, search, filter, compare, and receive personalized electric vehicle recommendations based on their preferences. 
 
# **WEBSITE DEMO**   https://wad-cs324-assignment4.vercel.app/ 

## **Features**

- **AI Purchase Predictor** — Recommends suitable electric vehicles based on budget, daily travel distance, city, and home charging availability.
- **Dynamic EV Browser** — Fetches vehicle data directly from MongoDB.
- **Real-Time Search** — Search vehicles by name.
- **Advanced Filtering** — Filter vehicles by budget, body type, and minimum driving range.
- **Sorting System** — Sort vehicles by price, name, and driving range.
- **Vehicle Comparison** — Compare up to two electric vehicles side by side.
- **Vehicle Specifications** — Display price, driving range, battery capacity, and seating capacity.
- **Recommendation Storage** — Saves AI recommendations and user preferences in MongoDB.
- **Lazy Image Loading** — Loads vehicle images as they enter the viewport.
- **Responsive Design** — Supports desktop and mobile layouts with collapsible navigation.
- **Form Validation** — Validates user inputs before generating recommendations.

## **Technology Stack**

- **Frontend** — HTML5, CSS3 and Vanilla JavaScript
- **Backend** — Node.js and Express
- **Database** — MongoDB Atlas
- **AI Integration** — OpenAI Responses API
- **API** — REST API and Vercel Functions
- **Deployment** — Vercel

## **Application Pages**

### **Home**

Introduces EV Hub, displays featured electric vehicles, and provides navigation to the EV Browser and AI Predictor.

### **Browse EVs**

Allows users to browse vehicle records, search by name, apply filters, sort results, and compare two vehicles.

### **AI Predictor**

Collects user preferences and generates personalized electric vehicle recommendations using the OpenAI API and MongoDB vehicle data.

## **Run Locally**

1. Install Node.js 22.
2. Open the project folder containing `package.json`.
3. Run `npm install`.
4. Copy `.env.example` to `.env` and configure your credentials.
5. Run `npm run seed` to add sample vehicle data to MongoDB.
6. Run `npm run dev`.
7. Open `http://localhost:3000` in your browser.

## **Environment Variables**

Copy `.env.example` to `.env` and configure the following variables.

- **MONGODB_URI** — MongoDB Atlas connection string.
- **MONGODB_DB** — Database name. Defaults to `ev_hub`.
- **OPENAI_API_KEY** — OpenAI API key used by the recommendation assistant.
- **OPENAI_MODEL** — OpenAI model name configured for recommendations.

Keep your `.env` file private and never upload credentials to GitHub.

## **AI Recommendation Flow**

1. The user enters their budget, daily travel distance, city, and charging availability.
2. JavaScript sends the information to `/api/recommend`.
3. The backend validates the user inputs.
4. Vehicle records are retrieved from MongoDB.
5. The OpenAI Responses API generates recommendations using the supplied vehicle data.
6. The recommendation is displayed on the AI Predictor page.
7. User preferences and the generated recommendation are saved in MongoDB.

## **API Endpoints**

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/vehicles` | Retrieves electric vehicle records |
| POST | `/api/recommend` | Generates and stores AI recommendations |

## **MongoDB Collections**

- **vehicles** — Stores vehicle names, prices, driving ranges, battery capacities, seating capacities, and body types.
- **recommendations** — Stores user preferences, AI recommendations, and timestamps.

## **Sample Vehicle Data**

The project includes sample records for the following electric vehicles.

- Kia EV6
- BYD Seal
- BYD Atto 3
- Audi e-tron
- Tesla Model Y
- Tesla Model 3

Vehicle prices and specifications are illustrative assignment data.

## **Deployment on Vercel**

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the required environment variables in Vercel Project Settings.
4. Deploy the project.
5. Test the EV Browser and AI Predictor on the deployed website.

## **Project Objective**

To develop an interactive electric vehicle platform that combines dynamic vehicle data, comparison tools, and AI-powered recommendations to help users choose an EV suited to their needs.