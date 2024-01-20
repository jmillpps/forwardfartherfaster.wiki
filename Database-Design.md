# Database Design - #ForwardFartherFaster Wiki

## Overview
This section outlines the database design for the #ForwardFartherFaster project. We use DynamoDB and GraphQL with AppSync for our database needs, focusing on a design that ensures data integrity, privacy, and efficient processing.

## Database Workflow
1. **Submission Process:**
   - The React.js frontend submits user entries through API Gateway.
   - A Lambda function is triggered to store the submission in DynamoDB.
2. **Data Storage:**
   - Submissions are stored with their text content.
   - No personal identifiable information (PII) is stored to comply with GDPR.
   - Submissions include a checksum for authenticity and database integrity.

## Data Structure
Each submission entry in the database will follow this structure:

```json
{
  "submission_id": "unique_identifier",
  "timestamp": "submission_time",
  "source_info": {
    "country": "source_country"
  },
  "content_analysis": {
    "type": "content_type",
    "length": content_length
  },
  "sentiment_analysis": {
    "sentiment": "overall_sentiment",
    "emotions": ["identified_emotions"]
  },
  "subject_classification": {
    "primary_category": "main_category",
    "secondary_categories": ["additional_categories"]
  },
  "content_quality": {
    "spam_flag": spam_indicator,
    "profanity_flag": profanity_indicator,
    "attack_attempt_flag": attack_attempt_indicator
  },
  "keywords_entities": {
    "keywords": ["relevant_keywords"],
    "named_entities": ["identified_entities"]
  },
  "actionable_insights": {
    "action_required": action_necessity,
    "urgency_level": "urgency_rating"
  },
  "anonymity_privacy": {
    "anonymity_level": "anonymity_rating",
    "data_sensitivity_flag": data_sensitivity_indicator
  },
  "user_feedback": {
    "user_intent": "intended_purpose",
    "user_emotional_state": "emotional_state"
  },
  "miscellaneous": {
    "tags": ["associated_tags"]
  }
}
