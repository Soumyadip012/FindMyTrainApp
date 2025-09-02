# FindMyTrainApp

A Java-based application to help users **search and track train information**—ideal for real-time train queries, schedules, and platform details.

---

##  Features

- **Train Lookup** – Search for trains by number or name.
- **Schedule Retrieval** – View arrival and departure times.
- **Platform Details** – Know platform numbers for stations.
- **Offline-First Architecture** – Efficient design with support for local data.
- **Extensible Structure** – Easy to add features like PNR status, live tracking, or seat availability.

---

##  Project Structure

FindMyTrainApp/
├── src/
│ └── main/java/com/findmytrain/
│ ├── Main.java # Application entry point
│ ├── TrainLookup.java # Core lookup logic
│ └── Train.java # Model class
├── .gitignore
└── README.md

yaml
Copy
Edit

---

##  Getting Started

### Prerequisites

- **Java JDK 8+** installed (ensure `java` and `javac` are on your PATH).
- (Optional) **Maven or Gradle** for build automation.

### Setup & Execution

1. **Clone the repository**

   ```bash
   git clone https://github.com/Soumyadip012/FindMyTrainApp.git
   cd FindMyTrainApp
Compile the code

bash
Copy
Edit
javac -d out src/main/java/com/findmytrain/*.java
Run the application

bash
Copy
Edit
java -cp out com.findmytrain.Main <train_number_or_name>
Example:

bash
Copy
Edit
java -cp out com.findmytrain.Main 12345
How It Works
Input Handling – Accepts train number or name from the user.

Data Processing – Looks up relevant train schedule and platform using local dataset or API.

Output – Displays train details clearly in console.

Example Usage
bash
Copy
Edit
$ java -cp out com.findmytrain.Main "Rajdhani Express"
Train Found:
• Number : 12345
• Name   : Rajdhani Express
• Origin : New Delhi (NDLS)
• Destination : Mumbai CST (CSTM)
• Departure : 18:00
• Arrival   : 07:30 (Next Day)
• Platform  : 2


