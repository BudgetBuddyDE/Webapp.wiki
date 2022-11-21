# Installation

0. Create an Supabase project. For more steps follow [this](https://supabase.com/docs/guides/examples) guide.

   0. Make sure to setup the database and the RLS policies which are defined in the [Database](./Database.md)-guide

   1. In order to fully support custom avatars for users, make sure to setup all required buckets as defined in the [Storage](./Storage.md)-guide.

1. Create an `.env`-file which stored our Supabase credentials like this
   ```
   REACT_APP_SUPABASE_URL=
   REACT_APP_SUPABASE_ANON=
   ```
2. Install dependencies

   ```shell
   npm i
   ```

3. Start the app

   ```shell
   npm start
   ```

4. Create an build

   ```shell
   npm run build
   ```
