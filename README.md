# `moncinema`
A Node.js MongoDB exercise using a cinema dataset. `index.js` connects to a local MongoDB server, creates a `Cinema` database, inserts a bunch of movie documents, deletes/reinserts one, then runs queries and updates on actors, directors, posters, showtimes, reservations, and age restrictions.
It is not a web app, it is more like a scripted MongoDB lab. The console output is the UI. That makes it useful as a compact example of inserts, nested arrays, `$push`, `$pull`, projections, and filtering inside arrays.
```bash
npm install
npm start
```
MongoDB needs to be running locally on `mongodb://localhost:27017`. `clean.js` is there if you want to reset things, but read it first before firing it off.
