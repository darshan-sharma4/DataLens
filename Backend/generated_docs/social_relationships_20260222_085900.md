# Documentation: social.relationships

**Schema:** `public`
**Generated:** 20260222_085900

## AI Description
The social.relationships table stores information about the relationships between users on a social platform, specifically who is following whom. It maintains a record of each unique follower-followed pair, with references to the respective user IDs in the social.users table. This allows for efficient management and analysis of user connections and social networks.

## Columns
| Name | Type | Nullable | Default |
|------|------|----------|---------|
| id | INTEGER | False |  |
| followerUserid | INTEGER | False |  |
| followedUserid | INTEGER | True |  |

## Primary Keys
- `id`

## Foreign Keys
- `{'columns': ['followedUserid'], 'referred_table': 'users', 'referred_schema': 'social', 'referred_columns': ['id']}`
- `{'columns': ['followerUserid'], 'referred_table': 'users', 'referred_schema': 'social', 'referred_columns': ['id']}`
