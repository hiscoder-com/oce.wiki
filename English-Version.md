# Setting up the site's OCE

## Locally

1. Clone the project `git clone git@github.com:texttree/oce.git`
2. Run package installation `cd oce && yarn`
3. Make a copy of `.env.local.example` and rename it to `.env.local`
    
    Here we need to specify two environment variables: `GITHUB_TOKEN` and `DATABASE_URL`
4. We get lists of apps and components from GitHub using GraphQL queries.
    
    Therefore, you need to [generate `GITHUB_TOKEN`](https://github.com/settings/tokens/new), set the lifetime to `no expiration`, do not select scopes
5. We use [`Prisma`](https://www.prisma.io/nextjs) as the ORM for the database
6. As a database, we use a cloud instance of `PostgreSQL` ([`Supabase`](https://supabase.com/database))
7. For local development, you can use [local](https://supabase.com/docs/guides/cli/local-development)
 or the cloud version of `Supabase`.

    In `Supabase`, you need to create a new project, go to Settings -> Database, take the URI in the `Connection string` block and set it to `.env.local`.

    For the local version of `Supabase` there will be something like this:

    `DATABASE_URL=postgresql://postgres:postgres@localhost:54322/postgres`
8. In order to create tables in the database, you need to run `yarn seed`
9. To check that everything was created correctly, run the command `npx dotenv -e .env.local -- npx prisma studio` in the console
10. The `Prisma` web interface should start. If there are any errors, try running `npx prisma generate`
11. You can now run `yarn dev` and navigate to http://localhost:3000, the [apps](http://localhost:3000/apps) and [components](http://localhost:3000/components) the repositories should be loaded. On the main page, the block with components and apps will be empty, since the data is taken from the database there.
12. The database is populated when the hook in the GitHub repository is triggered. To configure locally, do the following:
13. Launch the site if it is not already running

    `yarn dev`
14. Configure [`Ngrok`](https://ngrok.com/download) and run on `3000` port

    `ngrok http 3000`

    You will see something like this
    ```
    Web Interface http://127.0.0.1:4040
    Forwarding https://9a0b-43-1-42-21.eu.ngrok.io -> http://localhost:3000
    ```
    
    This is how we set up the tunnel, and all requests to `https://[URL-ID].eu.ngrok.io` will be redirected to our site `http://localhost:3000`

    In `Web Interface` we can see all incoming requests and responses from our API
15. Now [configure our repository](#how-to-add-a-component-or-app)


## On server

1. To deploy the project, we use [`Netlify`](https://www.netlify.com/with/nextjs/)
2. If you are using `Supabase`,

    then during the first build, you need to specify in the environment variables `DATABASE_URL` the url to connect to the database

    `postgresql://postgres:[PASSWORD]@db.[HOST].supabase.co:5432/postgres`

    and run additional commands
    
    `npx prisma generate && yarn build`
3. After the build, we need to replace `DATABASE_URL` with a  `Connection pooling` link
    
    `postgres://postgres:[PASSWORD]@db.[HOST].supabase.co:6543/postgres?pgbouncer=true&connection_limit=1` and return the command

    `yarn build`

    [More about setup](https://dev.to/prisma/set-up-a-free-postgresql-database-on-supabase-to-use-with-prisma-3pk6)


# How to add a component or app

## Basic setup

1. In order for your app or component to be displayed in the list, just add the topic `scripture-open-components` for a component or `scripture-open-apps` for an app

## Advanced setup

If you want the component to display dependencies, then you need to correctly configure the repository
1. Create file `oce.json`
    ```JSON
    {
      "name": "npm/@texttree/projector-mode-rcl",
      "version": "0.5.3",
      "date": "2022-04-14",
      "logo": "https://raw.githubusercontent.com/texttree/projector-mode-rcl/master/images/logo.png",
      "dependencies":["npm/core-js", "npm/@texttree/filter-translation-words-rcl"]
    }
    ```

    `name` is the name of the package. For apps is not filled. This name will be used for binding through dependencies.

    Since the name may coincide in different languages, we use the prefix

    **js** - `npm/`

    **php** - `composer/`

    **ruby** - `gem/`

    **python** - `pip/`

    `version` - the latest version of the component or app

    `date` - date when the app or component was published (YYYY-MM-DD)

    `logo` - link to app logo. If not specified, it will be taken from `https://raw.githubusercontent.com/[repo]/master/images/logo.jpg`
    
    `dependencies` - is an array of dependencies. Here we specify the names of the packages with a prefix.
2. Add a webhook so that when changes are made in the `oce.json` file or in the description, adding topics, etc. - these changes were recorded in the database

    Go to Settings -> WebHooks -> Add Webhook

    **Payload URL** - `https://oce-site.netlify.app/api/webhook` for production, `https://[URL-ID].eu.ngrok.io/api/webhook` for local work

    **Content type** - `application/json`

    **Which events would you like to trigger this webhook?** - `Let me select individual events.`

    Checking `Pushes` and `Repositories`

    Adding a webhook
3. At this moment, a ping request will pass, and the data on the repository, as well as the data from the `oce.json` file, will be written to the database