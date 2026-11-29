![beta development](https://img.shields.io/badge/beta-development-green?style=flat-square)
![Hireable](https://cdn.rawgit.com/hiendv/hireable/master/styles/default/yes.svg)

# 💻 Odin Book (BETA)

<h2 align="center">Web View</h2>
<p align="center">
<img src="./web.png" style="text-align: center;"alt="webview"/>
</p>
<h2 align="center">Mobile View</h2>
<p align="center">
<img src="./mobile.png" alt="mobileview"/>
</p>

- **Odin Facebook** is a mini blog that allows users to publish new posts about a variety of topics.

### Technologies Used

In this app we used the following technologies:

HTML | CSS(SASS) | Ruby | Rails 
------------ | ------------- | ----------- | -----------
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/61/HTML5_logo_and_wordmark.svg/1200px-HTML5_logo_and_wordmark.svg.png" width="50" /> | <img src="https://img.icons8.com/windows/64/000000/sass.png"> | <img src="https://miro.medium.com/max/600/0*7asj1rKS8d2mead_.png" width="50"/> | <img src="https://upload.wikimedia.org/wikipedia/commons/6/62/Ruby_On_Rails_Logo.svg" width="50"/>

# Entity Relationship diagram

![Facebook database ER design](diagram.png)


## ✨ Live Demo

You can look at it [here](https://desolate-badlands-67931.herokuapp.com)

## 🚀 Getting Started

### Clone

```sh
git clone git@github.com:stratospherique/odin-facebook.git
cd odin-facebook
```

### Run with Docker (recommended)

Requires Docker Desktop with the Compose plugin.

```sh
docker compose up -d --build
```

Open <http://localhost:3000>. The web container waits for PostgreSQL, creates and migrates the database, then starts Rails on port 3000.

Useful commands:

```sh
docker compose logs -f web                              # follow app logs
docker compose exec web bundle exec rails console       # Rails console
docker compose exec -e RAILS_ENV=test web bundle exec rspec  # tests
docker compose down                                     # stop (keeps the database)
```

The database lives in the `postgres_data` volume; use `docker compose down -v` to delete it.

### Run without Docker

Requires Ruby 2.7+ and PostgreSQL.

```sh
bundle install
bundle exec rails db:create db:migrate
bundle exec rails s
```

Set `DATABASE_HOST`, `DATABASE_USERNAME`, and `DATABASE_PASSWORD` if your local PostgreSQL credentials differ from the defaults in `config/database.yml`.

## Tests (Models + controllers + views)
```sh
bundle exec rspec
```

## Author

:male_detective: Ahmed Mahfoudh

- [Github](https://github.com/stratospherique)
- [Linkedin](https://www.linkedin.com/in/ahmed-mahfoudh/)
- [Twitter](https://twitter.com/AhmedMahfoudh8)
- [Email](mailto:ahmed.mahfoudh1991@gmail.com?subject=Website%20Inquiry)

👤 **Jorge Fernando Rincón Figueroa**

- Github: [@jofer86](https://github.com/jofer86)
- Twitter: [@JoferDev](https://twitter.com/JoferDev)
- Linkedin: [in/fernando-rincon-figueroa/](https://www.linkedin.com/in/fernando-rincon-figueroa/)

## 🤝 Contributing

Contributions, issues and feature requests are welcome!

Feel free to check the [issues page](issues/).

## Show your support

Give a ⭐️ if you like this project!

> “There is no exercise better for the heart than reaching down and lifting people up.” 
John Holmes