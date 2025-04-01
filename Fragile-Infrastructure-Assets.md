# The Sobie Infrastructure Environment as of MARCH '25

## Overview 



## Inventory of Infrastructure Assets

- 1️⃣ :octocat: barrycumbie/sobie (private, deprecated) 
- 2️⃣ :octocat: barrycumbie/sobieconference.org (private, fall 24 cis 486 dev stuff)
- 3️⃣ :octocat: theSobie/sobieconference.org (public, "near production" front end code) 
- 4️⃣ :octocat: theSobie/sobieconference.org (private, PRODUCTION back end code to send email w/ `.env`) 
- :five: https://sobieconference.org on bluehost (I have a domain we can mimic, test on) 

const uri = process.env.MONGO_URI;
const nodemailerEmail = process.env.NODEMAILER_EMAIL;
const nodemailerPass = process.env.NODEMAILER_PASS;

## 1️⃣ :octocat: barrycumbie/sobie 

- This repo is both obsolete & deprecated (meaning you don't need anything from it). 
- This was Cumbie's very first take on the redesign from sometime in 2023
- Of value was the `VINTAGE` branch which is a front-end "code scrape" (i.e., no backend .php stuff, if any was there, like the /admin.php page that let you see all the user data)

⭐ ⭐ the `VINTAGE` branch is deleted and is now 👉🏼 :octocat: barrycumbi/theSobieCo branch 'sobie2023' ⭐ ⭐ 

Here's some stuff of value, maybe

```markdown 
User Stories
**As a** possible conference attendee **I want** to learn about the conference **So that** I can attend
**As a** sobie author **I want** to submit to the conference **So that** I can share my research
**As a** sobie admin **I want** to update conference details **So that** I can keep everyone up-to-date
```

## 2️⃣ :octocat: barrycumbie/sobieconference.org

- https://github.com/barrycumbie/sobieconference.org
- private (access upon request, but LM & JM have it)
- it does have a public readme => https://barrycumbie.github.io/sobieconference.org/ 
- Fall 2024 CIS 486 stuff
- a ton of good code, just buried in branches and not deployed

### some peeks into it 👀 

**closed issues**

<img width="564" alt="Screenshot 2025-03-31 at 10 15 33 AM" src="https://github.com/user-attachments/assets/8c3d4876-4ebf-4202-83fb-1612c9956edc" />

**open issues**
<img width="564" alt="Screenshot 2025-03-31 at 10 15 24 AM" src="https://github.com/user-attachments/assets/4381c67b-e2b6-4bb1-b906-e2d83b3344e0" />

**branch madness**
<img width="374" alt="Screenshot 2025-03-31 at 10 15 08 AM" src="https://github.com/user-attachments/assets/ebd8a458-c1b9-4080-be83-62f5a6581dec" />

**dir structure**
<img width="684" alt="Screenshot 2025-03-31 at 10 14 59 AM" src="https://github.com/user-attachments/assets/95abae5e-a38d-45c1-a6d9-ee7e6b6389a8" />






## 3️⃣ :octocat: theSobie/sobieconference.org (public, "near production" front end code) 

- https://github.com/thesobie/sobieconference.org
- public 
- all in `docs/` with an :octocat: pages test deploy
- this is "near production", very close to what is on sobie actual, yet not synced and likely slight fragmentation

⭐ ⭐ a good place to look at hardcoding/mocking front end data objects ⭐ ⭐ 

⚠️ the code here turns off the link to the actual sobie controller that emails Dr. Malone. You must spin up a local sobieController app (:four:) to test this and make it run

https://github.com/thesobie/sobieconference.org/blob/31b69c3bcbdb8fe1980563c1b5ad6a08ac1fb5f8/docs/scripts/sobie-register.js#L380-L382  

## :four: :octocat: theSobie/sobieconference.org 

- private
- PRODUCTION back end code via paid Render instance, currently deployed in APR '25 
- received front end register and sends email using a email credentials in the `.env`
- Instead of `app.js` = > `sobieController.js` 
- this is "headless", no `res.send` 
 
To use locally, spin up your own `meen` app and include a test email (yours?) 

```bash 
const uri = process.env.MONGO_URI;
const nodemailerEmail = process.env.NODEMAILER_EMAIL;
const nodemailerPass = process.env.NODEMAILER_PASS;
```

note: all the `mongo` code is commented out so you don't have to worry about it but may need to put in a dummy value for that `MONGO_URI` variable. 

sample `.env` for your local test app
```bash
MONGO_URI = 'dummy' 
NODEMAILER_EMAIL = "yourTestEmail"
NODEMAILER_PASS = "aHashOfYourEmailPassword"
```

`sobieController.js`

```javascript

require('dotenv').config()

// Requirements
const express = require('express')
const app = express()
const bodyParser = require('body-parser')
const { ObjectId } = require('mongodb')
const port = (process.env.PORT || 3000)
const { MongoClient, ServerApiVersion } = require('mongodb');
const cors = require('cors');
const nodemailer = require('nodemailer');
const uri = process.env.MONGO_URI;
const nodemailerEmail = process.env.NODEMAILER_EMAIL;
const nodemailerPass = process.env.NODEMAILER_PASS;
const path = require('path');

// CORS configuration
const corsOptions = {
  origin: '*', // Allow all origins
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS'], // Allow all methods
  allowedHeaders: ['Content-Type', 'Authorization'], // Allow these headers
  credentials: true, // Allow cookies to be sent with requests
  optionsSuccessStatus: 200 // For legacy browser support
};

// Nodemailer configuration
const transporter = nodemailer.createTransport({
  name: 'mail.sobieconference.org',
  host: 'mail.sobieconference.org',
  port: 465, //outgoing port 
  secure: true, // use false for STARTTLS; true for SSL on port 465
  auth: {
    user: nodemailerEmail,
    pass: nodemailerPass,
  },
  tls: {
    rejectUnauthorized: false, //needed for sending via bluehost 
  }
});

// Swagger configuration
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));
app.use(bodyParser.urlencoded({ extended: true }));
app.use(express.static(__dirname + '/public'));
app.use(cors(corsOptions));
app.use(bodyParser.json());

// Create a MongoClient with a MongoClientOptions object to set the Stable API version
// const client = new MongoClient(uri, {
//   serverApi: {
//     version: ServerApiVersion.v1,
//     strict: true,
//     deprecationErrors: true,
//   }
// });

// Setting MongoDB parameters
// const db = client.db("test");
// const registrations = db.collection("registrations");



// // --- SECURED ENDPOINTS
// app.get('/read', async (req, res) => {
//   try {
//     console.log('Accessing /read route');
//     await client.connect(); // Connect to MongoDB
//     console.log('Connected to MongoDB');
    
//     // Fetch data from the "registrations" collection
//     let result = await db.collection("registrations").find({}).toArray();
//     console.log('Fetched Data:', result);
    
//     // Render the 'read' template with data and a page title
//     res.render('read', {
//       registrantData: result,
//       pageTitle: 'MongoDB Results' // Set a title for the page
//     });
//   } catch (error) {
//     console.error('Error in /read route:', error);
//     res.status(500).send("Internal Server Error"); // Send an error response
//   } finally {
//     await client.close(); // Ensure the connection is closed
//   }
// });

// app.get('/profile/:id', async (req, res) => {
//   const userId = req.params.id;
//   await client.connect();
//   let user = await client.db("test").collection("registrations").findOne({ _id: new ObjectId(userId) });
//   if (user) {
//     res.render('profile', {
//       user: user,
//       pageTitle: 'Profile - ' + user.firstName + ' ' + user.lastName
//     });
//   } else {
//     res.send("User not found");
//   }
// });



app.post('/register', async (req, res) => {
  console.log('in register');
  console.log('req.body: ', req.body.registrationData); 
  console.log('req.body.email: ', req.body.emailBody); 
  console.log('req.body.html: ', req.body.htmlBody); 

  let register = req.body.registrationData;

  // register.registrantName: ', ',
  //   register.email: '',
  //   register.firstSobie: '',
  //   register.studentStatus: '',
  //   register.student: [ [Object] ],
  //   register.faculty: [ [Object] ],
  //   register.hotel: '',
  //  register. researchStatus: '',
  //   register.submissionType: '',
  //   register.title: '',
  //   register.coauthors: '',
  //   register.studentCollaboration: '',
  //   register.collaborationPreference: '',
  //   register.abstract: '',
  //   register.area: '',
  //   register.proceedings: '',
  //   register.details: '

  
  try {
   
    // if (!register.email) {
    //   console.log("Request Error", req.body.register);
    //   return res.status(400).send("Bad Request");}
    
    const mailOptions = {
      from: nodemailerEmail,
      //cc: `kdmalone@una.edu`, <==commented out for test, but in your email to test out the CC: function 
      to: register.email,
      subject: 'SOBIE \'25 Registration',
      text: `${req.body.emailBody}
`
    };

    // await registrations.insertOne(req.body);
   
    transporter.sendMail(mailOptions, function (error, info) {
      if (error) {
        console.error('Error:', error);
        res.status(500).send("Failed to send email");
      } else {
        console.log('Email sent:', info.response);
        res.json({success : req.body.emailBody, status : 200, info: info.response});
      }
    });
 
  } catch (error) {
    console.error('Error in /register:', error);
    res.status(500).send("Internal Server Error");
  } finally {
      
    // await client.close();
  }
});

// Listen to the port from the environment or 5500
app.listen(port, () => console.log(`Server is running...on ${port}`));

```

and the dependencies in `package.json`: 

```javascript 
...
"dependencies": {
    "body-parser": "^1.20.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.7",
    "ejs": "^3.1.10",
    "express": "^4.21.2",
    "mongodb": "^6.13.0",
    "nodemailer": "^6.10.0",
    "nodemon": "^3.1.9"
  }
...
```

and the **dir structure**

<img width="880" alt="Screenshot 2025-03-31 at 10 13 59 AM" src="https://github.com/user-attachments/assets/d6156b97-fe7e-4f4d-beab-14eaccf36088" />

## :five: sobieconference.org 

- aka `live` `production` `actual` 
- on bluehost, good ol' ftp 
