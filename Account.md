# Database connectie
Hij haalt de database op via een hostlink en die wordt opgehaald uit het .env bestand. Dat wordt gedaan omdat in het .env bestand gevoelige gegevens zitten. Door .gitignore wordt .env ook niet mee gestuurd naar de github bij het pushen.
```js
require(`dotenv/config`);
const mongoose = require(`mongoose`);
const uri = process.env.DB_HOST;

// establishing connection
mongoose
  .connect(uri, {
    useNewUrlParser: true,
    useUnifiedTopology: true,
  })
  .then(() => {
    console.log(`connected to mongo`);
  })
  .catch((err) => {
    console.log(err);
  });

```
# Routes
Hier staan alle routes naar alle pagina's die temaken hebben met account, ook staat de 404 hier weergegeven. Als de gebruiker de specifieke / intypt dan wordt de pagina gerendered.
```js
// routes
app.get(`/login`, (req, res) => {
  res.render(`login`);
});

app.get(`/register`, (req, res) => {
  res.render(`register`);
});

app.get(`/`, magIk, async (req, res) => {
  console.log(req.user._id);
  req.session.userEmail = req.user.email;
  const loggedUser = await User.findOne({ email: req.user.email });
  console.log(loggedUser);
  // eslint-disable-next-line no-negated-condition
  try {
    if (loggedUser.profile) {
      res.redirect(`/profile/${req.user._id}`);
    } else {
      res.redirect(`profile/create`);
    }
  } catch (err) {
    console.log(err);
  }
});

app.get(`/logout`, (req, res) => {
  req.logout();
  res.redirect(`login`);
});

app.get('/chat', magIk, chatController.chatWindow)

app.get(`*`, (req, res) => {
  res.send(`NOPE 404`, 404);
});
```
# Model
Hier is het schema. Daar zet ik in wat er moet gebeuren in de database. Dus email is een type string en moet uniek zijn.
```js
const UserProfile = new mongoose.Schema({
  name: {
    type: String,
    required: true,
  },
  sport: {
    type: String,
  },
  bio: {
    type: String,
  },
  upload: {
    type: String,
  },
  likes: {
    type: Array,
  },
});

const UserForm = new mongoose.Schema({
  email: {
    type: String,
    require: true,
    unique: true,
  },
  password: {
    type: String,
    require: true,
  },
  birthdate: {
    type: String,
    require: true,
  },
  sex: {
    type: String,
    require: true,
    default: undefined,
  },
  profile: {
    type: UserProfile,
    required: false,
    default: undefined,
  },
});
```
# Register
De gebruiker heeft alle velden ingevult en drukt op "maak account aan". Zodra dat gebeurt is wordt de onderstaande code geactiveerd als het ware. Ten eerste wordt het wachtwoord gehashed met bcrypt. Vervolgens pakt hij alle tables uit de variabele user en gaan hij alle velden langs voor wat er ingevult is door de gebruiker. Dan worden alle gegevens in de database opgeslagen. Als dat lukt wordt de gebruiker doorgestuurd naar login om vervolgens te kunnen inloggen. Als dat niet lukt dan wordt de error gecatcht en dan krijgt de gebruiker een error in zijn/haar scherm.
```js
app.post(`/registered`, async (req, res) => {
  try {
    req.body.password = bcrypt.hashSync(req.body.password, 10);
    const user = new User(req.body);
    console.log(req.body);
    const result = await user.save();
    res.redirect(`login`);
  } catch (error) {
    res.status(500).send(error);
  }
});
```
# Bronnen
https://mongoosejs.com/docs/documents.html

https://nodejs.org/en/docs/

https://www.npmjs.com/package/bcrypt

https://stackoverflow.com/

https://www.youtube.com/channel/UCFbNIlppjAuEX4znoulh0Cw