# V2RuleBotChallengeActionRobotChallengeVerifiedBots

What a verified bot of each category gets on this rule: allow (skip the challenge), challenge (as any visitor) or block (403). An omitted category is allow. On PATCH, only the supplied categories change. Applies only to bots Quant verifies; AI training crawlers are never verified and are always challenged.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search** | **str** | Search crawlers: Googlebot, Bingbot, Applebot, DuckDuckBot, Yandex, Baidu | [optional] [default to 'allow']
**ai_search** | **str** | AI search and user fetchers: OAI-SearchBot, ChatGPT-User, PerplexityBot, Meta-ExternalFetcher | [optional] [default to 'allow']
**preview** | **str** | Link previews: Facebook, WhatsApp, LinkedIn, X, Telegram, BingPreview | [optional] [default to 'allow']
**monitor** | **str** | Uptime monitors: UptimeRobot, Pingdom | [optional] [default to 'allow']
**other** | **str** | Other verified bots: AdsBot-Google, Mediapartners-Google, GoogleOther, adidxbot | [optional] [default to 'allow']

## Example

```python
from quantcdn.models.v2_rule_bot_challenge_action_robot_challenge_verified_bots import V2RuleBotChallengeActionRobotChallengeVerifiedBots

# TODO update the JSON string below
json = "{}"
# create an instance of V2RuleBotChallengeActionRobotChallengeVerifiedBots from a JSON string
v2_rule_bot_challenge_action_robot_challenge_verified_bots_instance = V2RuleBotChallengeActionRobotChallengeVerifiedBots.from_json(json)
# print the JSON string representation of the object
print(V2RuleBotChallengeActionRobotChallengeVerifiedBots.to_json())

# convert the object into a dict
v2_rule_bot_challenge_action_robot_challenge_verified_bots_dict = v2_rule_bot_challenge_action_robot_challenge_verified_bots_instance.to_dict()
# create an instance of V2RuleBotChallengeActionRobotChallengeVerifiedBots from a dict
v2_rule_bot_challenge_action_robot_challenge_verified_bots_from_dict = V2RuleBotChallengeActionRobotChallengeVerifiedBots.from_dict(v2_rule_bot_challenge_action_robot_challenge_verified_bots_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


