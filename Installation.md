## Installation

1.Clone the repo

```bash
$ git clone https://github.com/IsmiKin/simplecompany.git
```

2.Configure the database file (config/database.yml)

```yml
development:
  host: 127.0.0.1
  adapter: mysql2
  encoding: utf8
  database: simplecompany
  username: admin
  password: admin
  pool: 5
  timeout: 5000
  ...
```

3.Make sure all dependencies in your Gemfile are available to your application.

```bash
$ bundle install
```

4.Install all the javascript/css libraries

```bash
$ bower install
```

5.Run the app

```bash
$ ruby simplecompany.rb
```