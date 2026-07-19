# Helix Pod Pipeline

Helix Pod Pipeline is a personal, read-only content discovery tool that retrieves publicly available Reddit posts and comments related to sugar-free diets, nutrition, fitness, and healthy lifestyle habits.

The project is intended to help organize relevant public discussions and make it easier to review useful community information.

## Purpose

The application uses Reddit’s Data API to:

- Search for publicly available posts related to user-provided topics
- Retrieve public comments associated with relevant posts
- Organize content for personal review and topic analysis
- Identify recurring themes in discussions about nutrition and healthy living

The application does not create or modify Reddit content.

## Read-Only Access

Helix Pod Pipeline will not:

- Create posts or comments
- Reply to users
- Vote on content
- Send private messages
- Follow users
- Perform moderation actions
- Access private Reddit content
- Modify or delete Reddit content

## Intended Communities

Initial read-only access may include publicly available content from communities such as:

- `r/sugarfree`
- `r/HealthyFood`
- `r/nutrition`
- `r/EatCheapAndHealthy`
- `r/Fitness`
- `r/WeightLossAdvice`

The list may change as the project develops. Access will remain limited to publicly available posts and comments relevant to user-requested topics.

## Why the Reddit Data API Is Needed

This project runs as an external application outside Reddit’s hosted Devvit environment.

It requires standard OAuth credentials to authenticate with Reddit’s Data API:

- `REDDIT_CLIENT_ID`
- `REDDIT_CLIENT_SECRET`

The application is designed as part of an external local data-processing workflow and does not require Devvit’s posting, subreddit installation, interface, or hosted application features.

## Data Handling

The application is intended to process only publicly available Reddit content.

It will not intentionally collect passwords, private messages, private subreddit content, or other non-public account information.

The project will be designed to respect Reddit’s API rate limits, developer terms, and applicable data-access policies.

## Configuration

Create a `.env` file locally:

```env
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=helix-pod-pipeline/1.0 by u/your_reddit_username
