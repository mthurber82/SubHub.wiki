Prerequisites:
* Ensure that you code has an env variable of JAWSDB_URL, ex in connection.js file:

if (process.env.JAWSDB_URL) {
  sequelize = new Sequelize(process.env.JAWSDB_URL);
} else {
  sequelize = new Sequelize(
    process.env.DB_NAME,
    process.env.DB_USER,
    process.env.DB_PASSWORD,
    {
      host: "localhost",
      dialect: "mysql",
      port: 3306,
    }
  );
}

Steps
1. Sign in to heroku and click New>Create New App
2. Give the app a name and create
3. Connect to heroku instance using the following in terminal in VS code: heroku login
4. You will be prompted to sign in with a link 
5. Run: git init
6. Run: heroku git:remote -a <YourappName>
7. git add. 
8. git commit -am "make it better"
9. git push heroku main
10. Create the link to mysql with the following: heroku addons:create jawsdb (if you have no payment method on file you will be asked to put one in before running this command. It will give you the link to get this done.)
11. A new env variable will be created under Settings>Config Vars in heroku
12. To seed the db, run heroku run node seeds/seed.js (or whatever your file path is)

Helpful links:
* https://devcenter.heroku.com/articles/jawsdb
* https://devcenter.heroku.com/articles/config-vars