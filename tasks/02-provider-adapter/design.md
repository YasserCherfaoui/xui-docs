# Design: Provider Adapter

## Modules
- `src/provider/mod.rs`:
  - `Author { id, name, username }`
  - `Post { id, text, author, created_at, like_count, repost_count, reply_count, liked, reposted }`
  - `FeedPage { posts, next_token }`
  - `XProvider` trait returning boxed `Send` futures (zero extra macro crate needed).
- `src/provider/official.rs`:
  - `OfficialXApiProvider` with `base_url` (defaults to `https://api.x.com`), `access_token`, `user_id`, optional `bearer_token`, and `reqwest::Client`.
  - Endpoints:
    - Home feed: `GET /2/users/{id}/timelines/reverse_chronological`
    - Create / reply / quote post: `POST /2/tweets`
    - Like post: `POST /2/users/{id}/likes`
    - Repost: `POST /2/users/{id}/retweets`
