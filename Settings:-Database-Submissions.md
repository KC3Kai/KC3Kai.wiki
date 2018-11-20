This page goes through what kind of data is being submitted when you enable data submission options.
## Submission Table
|        | Development/ Construction | Drops | Enemy Data | Event Info | AACI Trigger | Routing | Abnormal Damage | Air Battle |
|:------:|:-------------------------:|:-----:|:----------:|:----------:|:------------:|:-------:|:---------------:|:----------:|
| TsunDB |            YES            |  YES  |     YES    |     YES    |      YES     |   YES   |       YES       |     YES    |
|  PoiDB |            YES            |  YES  |     YES    |     YES    |      NO*     |    NO   |        NO       |     NO     |
| OpenDB |            YES            |  YES  |     YES    |     NO     |      NO      |    NO   |        NO       |     NO     |
* AACI is submitted in poi-plugin-report, but KC3 does not submit it.

## TsunDB Extra Submission
This option will allow you to submit gunfit related data. You can review what kind of data is currently being sought after in the Strategy Room. To prevent abuse, your name and player ID is also sent for verification. Hence, this setting is separate from the normal TsunDB Submission.