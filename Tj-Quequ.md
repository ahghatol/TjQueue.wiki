# Tj Queue 

## Background 
Currently, many of our extension sends notifications instantly which could creates a problem while processing bulk notifications. Also, there is no log to identify whether notification is processed. 

Each Extension should handle bulk activity and maintain logs of each activity.

## Solution
This extension will provide facility to queue data and process queue as per priority and fist in first out basis.
Data will be deleted from queue once its executed successfully. Each try will be saved in queue history table. History table will have both records. I.e failed and succeed 

We have different use cases where we need to queue.
Each provider will have separate cron url with provider name in url.
E.g 
1. Tj notification email
2. Jmail alert
3. JTicketing email

History table also will get cleaned up after some time interval.
Triggers on After TJQueue Processed : Integrator can use this different purpose like maintain history permanently.

## Implementation Details


