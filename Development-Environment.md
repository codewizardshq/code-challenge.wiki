# Requirements

* Python 3.6 or later (pyenv recommended for system with multiple versions of Python)
* A recent version of NodeJS
* MySQL (optional but recommended)

# Dev Setup ( Python ) 
* Clone repository with `git clone https://github.com/codewizardshq/code-challenge.git`
* Install Pipenv: `pip install -U pipenv` (only needs to be ran once)
* Install dependencies: `pipenv install --dev` (only needs to be ran once)
* Start Pipenv shell: `pipenv shell` (needs to be ran every time you return to this terminal)
* Create a new user and database in your local MySQL Server. You can execute the following SQL statements (as the root MySQL user) to create the user and database as defined in `CodeChallenge/config.py`. 

```mysql
CREATE DATABASE code_challenge_local;
GRANT ALL PRIVILEGES ON *.* TO 'cc-user'@'localhost' IDENTIFIED BY 'password';
GRANT SELECT ON *.* TO 'cc-user'@'localhost';
```
  * If you do not have MySQL installed, under **DevelopmentConfig** you can change `SQLALCHEMY_DATABASE_URI` in `CodeChallenge/config.py` to use a SQLite URI. Example: `SQLALCHEMY_DATABASE_URI = "sqlite3:///Hackathon.db"` 

* Create a `.flaskenv` file with the following contents:
```sh
FLASK_ENV="development"
FLASK_APP="application.py"
FLASK_DEBUG=1
```
* Run `flask db init` to create tables in MySQL using the models as defined in `CodeChallenge/models.py` (only needs to be ran once)
* Run `flask run` to launch the backend API server

## Development workflow with git
NOTE: Before pushing any changes to this repository, create a new branch with git with your changes:

* Creating a new branch: `git switch -c 'feature-some-new-feature'`
* Make and commit some changes with: `git commit -am 'added some new feature'`
* Push changes and create a new PR with GitHub: `git branch --set-upstream-to origin/feature-some-new-feature`

# Dev Setup ( vue ) 

Ensure vue-cli installed globally with either yarn. Do not commit a package-lock if you use npm for some reason. 

- `yarn global add @vue/cli`


Ensure vue-ui installed globally


```
yarn install
```

## Serving

### Use vue-ui ( recommended )

```
vue-ui
```

### Use yarn
```
yarn serve
```

## Build for production
```
yarn build
```
