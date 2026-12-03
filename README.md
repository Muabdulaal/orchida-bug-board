# Orchida UAT bug board

The page behind the team's UAT bug board: https://muabdulaal.github.io/orchida-bug-board/

It holds no data. Bugs, screenshots and accounts live in a Supabase project and are only readable after signing in;
access is enforced by the database's row level security. The key in `index.html` is Supabase's public (publishable) key,
which is meant to be used in a browser.

Source and database scripts are kept in the team's private QA repository (`Project/Bug Board`).
