# 从淘米官方 CDN 补回的文件

`gameres/root/` 下这些文件原本缺失，但 kose_seer_ce 使用的客户端（`dll/NieoCore.swf` 及其模块）会请求它们。2026-12-14 从 `https://seer.61.com/<路径>` 取得，原样保存，未作修改。

- 只收录明文 SWF（文件头 `CWS`）；官方的 `dll/RobotAppDLL.swf`、`dll/RobotCoreDLL.swf` 是加密的，没有使用。
- 每个模块都核对过：它引用的 `com.robot.*` 类在当前客户端中都存在。`TaskPanel_142.swf`、`TaskPanel_795.swf` 引用了客户端没有的 `TaskController_142`、`TaskController_795`，所以没有收录。
- 这些是官方现在提供的版本，不一定与 2010 年的文件逐字节相同。

| 路径（相对 `gameres/root/`） | 字节 | SHA-256 |
| --- | ---: | --- |
| `module/com/robot/module/task/AilixunIntrude.swf` | 55295 | `5405bb1e8cae88b8a42d08ad732a0e9485c00c421719b68f12bdfe37cf1af793` |
| `module/com/robot/module/task/DoctorTrainTask.swf` | 13762 | `9028af3037957e9ac4afc54a79aa2244f42b187f93ab591d56eab8afa2fffac4` |
| `module/com/robot/module/task/ForgetfulShawnPanel.swf` | 21479 | `d2b8e65acd63807414f192be0815840cbcda207325e98a066128a3b2d970f6c3` |
| `module/com/robot/module/task/GhostShipTask.swf` | 370900 | `4c1113f088e2ab7ec1414cc9d41ba6d814ab2cb8f18ea9492c362c11b951bf62` |
| `module/com/robot/module/task/Instructor.swf` | 62346 | `a7a2d0727d1048d487e3cc0e5c7c00d1ce1adc7397a791b9eb458f06c95dd054` |
| `module/com/robot/module/task/MakeBasePanel.swf` | 75564 | `36b07450718104f5fdf52f615160587d2a0c17eed11379d3888982231484db69` |
| `module/com/robot/module/task/NewPlayerTraining.swf` | 15058 | `9e70a91c11848ac9f5a9002f43b8099288ae1fd4054d3e0a0540ed45c7f6cc83` |
| `module/com/robot/module/task/PirateFortFight.swf` | 69172 | `5557c32280fcbaf4f1598aad50a6113a7261a3bfc9b47e0c7f617ed2fcd66d65` |
| `module/com/robot/module/task/RescueSprites.swf` | 86788 | `d8168217bf580b6be7e3888e6d437f5a018964f39dd74793d7ce2cb6e969f772` |
| `module/com/robot/module/task/RescueTwoBrothersPanel.swf` | 473883 | `2162559977625587eaf2c2568fc3cc943901f6dc4cd273ebea2eecf958f5444c` |
| `module/com/robot/module/task/ShawnQuestion.swf` | 31907 | `dd4a35b67348dd576ebba1433e6e3cc1d082136043d5d2974b18fdc581c87a5a` |
| `module/com/robot/module/task/Task62Panel.swf` | 12231 | `15496e2964b06942b944c74cec2e6e9de4f6297fc5cf9197d58ec6e6576bc51d` |
| `module/com/robot/module/task/TaskPanel_463.swf` | 26565 | `d7543969a6b9f8024e398978bc7a0ec1adae7e999f4e45fdca23986656ee6bf0` |
| `module/com/robot/module/task/TaskPanel_618.swf` | 220882 | `5ea763e591730385bfe504fc3e74b9d4a9cc3588fd0d7ca24f7ddd1a56cf77ba` |
| `module/com/robot/module/task/TaskPanel_748.swf` | 93581 | `0b06ce84ca7bcdb332b4d0e8b5cf704f01e232ce511b4fed0838b6416ffce0b0` |
| `module/com/robot/module/task/TaskPanel_768.swf` | 111208 | `9a7b47e8c0957b15d9b8cc814609cc4deab3e4c03be1fe21dbd10904f3e3ee36` |
| `module/com/robot/module/task/TaskPanel_775.swf` | 77932 | `edca47952f42d6e89906c58c8b9633b9241a08760d89ab5fb076dc983e5122dd` |
| `module/com/robot/module/task/TaskPanel_947.swf` | 95488 | `5ee5c5ae351d8128e56790c149235b314c4e2237f3f0ff9969ce63092d92c3fd` |
| `module/com/robot/module/task/UnbelievableSpriteScholar/ChooseMatterPanel.swf` | 45573 | `1516b387390f5c79e776de31cf21e06090ef1db20150cb7a801d3e8e6c96b432` |
| `module/com/robot/module/task/UnbelievableSpriteScholar/OpenTempleDoor.swf` | 31352 | `6cad74c34455c26ba2803d9fa6a4bf06424224cb0007f207d8de2dcb8216923f` |
| `resource/Games/InstructorExam/Questions.swf` | 52821 | `ae1a1a2b9d463cca6793c7d4058110e0dd80bce5f61cb4b1c45b2670cc686008` |
| `resource/body/bailuenNpc.swf` | 38537 | `5a37b226256bbfdfcfa9d41cceee6cbde6a6e21c320764b323128f8a07fe65b3` |
| `resource/body/bailuenalert.swf` | 67265 | `01ee7a0dc321bebf9e899aa59a25e8f2b8240617c705b5fd3eb0411c646c7a55` |
| `resource/book/gamerule.swf` | 327141 | `e8f35a373a7e114c0545a62ab7b104f8d34508ba2ff859a86cb4e90b739b2759` |
| `resource/book/mimicard.swf` | 1686101 | `840fa61262f4f1a1b4e78a52ac070f51658091e40a5e97c319f3747bad0f54a8` |
| `resource/bounsMovie/PirateFortFightTask.swf` | 239014 | `1951465807a35768cc6506bfb6d4135108364a83d3b2a19a48f8a10ba9b1e652` |
| `resource/bounsMovie/bigfootogre.swf` | 13713 | `bf15179cd009f1d58484cb1e9e06e2a61120a3656644057b68ba24c796af2d7e` |
| `resource/bounsMovie/joinin.swf` | 256995 | `8bd3a0ea9c054f8923992d76b82971a5ea2cd015387b29b1f55fbe77ddb7fc6d` |
| `resource/bounsMovie/preemptiveOne.swf` | 1052140 | `29a6715f5fdb17a51b49787c8753c7054f9fdff30f33b2c662e1c62296abecd1` |
| `resource/bounsMovie/superNonoMovie.swf` | 45645 | `8c3bf3a1cefee7a931392fce19718944488eb660599924e0dc005f427dcee3af` |
| `resource/bounsMovie/task_748_1.swf` | 349319 | `41950ce3f880b2abd5560e114b3c18a4288512ebc90d59ade39602e0020da459` |
| `resource/bounsMovie/task_748_2.swf` | 617747 | `561c934124cce5cf7a4650d4530f252ae180fc6f613824322a1d1f9a159aec6a` |
| `resource/bounsMovie/task_748_3.swf` | 592636 | `d5b921b3d277eb90019e11f1e9e0a28d66b0ecbd460634cf4675ed9b32d2c301` |
| `resource/bounsMovie/task_748_4.swf` | 797868 | `eb07cd55746b88793b378bf945220dbaac64390ac0da56cd701b0b727214a9fa` |
| `resource/bounsMovie/task_748_5.swf` | 182763 | `d251dd9d625a6b3507820c4e17c1243332cf2ad9023d3ac29d86c8667c9dd1f1` |
| `resource/bounsMovie/task_768_2.swf` | 126868 | `3c6bae854a3f94b3ab65cc1e2735d387055a11d92e561ab2331d536dd58fe8b2` |
| `resource/bounsMovie/task_775_1.swf` | 308073 | `f73e73fff3441a983f161ec4d15ec3f9adef03835520909e8123dbf72e961483` |
| `resource/bounsMovie/task_775_2.swf` | 611484 | `3b520785d95eb062893c9969219491ddc56fdb2f3a2fbcc98289764ad16a29da` |
| `resource/bounsMovie/task_775_3.swf` | 469214 | `5460495dd47e9424aeb962551d8c42dd4803ae81f747926d870a63345803fc9a` |
| `resource/bounsMovie/task_775_4.swf` | 847980 | `e51e552cce296b5fbad4b3eec206a2a5693c1d291fd896bbbf7a26f3c90f48fa` |
| `resource/bounsMovie/task_775_5.swf` | 160794 | `40bfc45cbfbc904edc9308285fc63c2ffe93a6920f5bc7fc09d418fd001cd4a5` |
| `resource/bounsMovie/task_795_1.swf` | 204728 | `965bc254ca82ebb83e2ae83e7e5db34b7884d7c7427cb977338014e68d6c570d` |
| `resource/bounsMovie/task_811_4.swf` | 1303643 | `c65570adce87c45e82ed574195be9e32b10fda1acbf6ed71cfdc53665d7056f7` |
| `resource/bounsMovie/task_819_4.swf` | 366763 | `b954667ec3b56b8f87cefe86c6588f4f65b1b98c576a4cde5b64815ff0871e84` |
| `resource/bounsMovie/task_947_1.swf` | 300933 | `d25d196afd340fc32091fbd56908717f2194b47b9a5ba557339b0b02b6949f5b` |
| `resource/bounsMovie/task_947_2.swf` | 949269 | `a599fb9a62caa947616bb5ef8e68222d67c933dd675dc14f6cd0645eb2b6df90` |
| `resource/bounsMovie/task_947_3.swf` | 405496 | `f3f909352ff57a2c45eabe67c84c1f529dfbba3a1d6cdceb43ebf4274bb3e088` |
| `resource/eff/shotEffect.swf` | 410483 | `519cd81f7f328d2089063974d6909a39ee6f893aae78e37aaeb651b49cdc78b0` |
| `resource/module/RequestCode/registerCode.swf` | 50200 | `72c35c5506c34d15ce32f69839863a7fbfd5add5ccf865ccc315ff03317079f7` |
| `resource/task/icon/131.swf` | 7738 | `f2ee1cd25dd55d1a6d7a449c88918f0a87b2b25ccf0a30b463fb0ae4b3d92cf2` |
| `resource/task/icon/142.swf` | 16653 | `a734130b4c157dbc2f943adcc2d3932ba9e07dd1111ce533db15f7dae4333bae` |
| `resource/task/icon/463.swf` | 3490 | `94093458ac2ed6ec151ab79a351492c1b000ef466893ad0bb0ff4737df4add7a` |
| `resource/task/icon/618.swf` | 3511 | `ec5d06464d8c786c525d01f8cea9e9aef3a57d50d87f13a700667be72c94e256` |
| `resource/task/icon/620.swf` | 2584 | `092b923b8406b7aceaebc569dad49de6f9db550192d2d1f18cc647d3b565448e` |
| `resource/task/icon/748.swf` | 4440 | `1e07b63c96192faf6565f54114f8ee7c09064da4ad7b03d42fdc13bcbb335fae` |
| `resource/task/icon/768.swf` | 6700 | `83219c26ea907b99b0ab50be9a0e973cd7c71aea3026bce8072256e8f8e54747` |
| `resource/task/icon/775.swf` | 4751 | `1ca2f11fe6e80dd33425045ca4002e6f80ee80b5d52bdd33abfdbb577b48ed84` |
| `resource/task/icon/795.swf` | 6700 | `83219c26ea907b99b0ab50be9a0e973cd7c71aea3026bce8072256e8f8e54747` |
| `resource/task/icon/947.swf` | 3422 | `e7b528d9e3bb8ffe3357e68c27d5618e8622eec53434a21f89eb55ad448acd29` |
| `resource/task/instructor/seerInstructor.swf` | 65535 | `5f3453d3bd05556a81238a7f1f2d3350e852205e12c9d6c4bf578dcf47145a45` |
| `resource/task/novice.swf` | 119214 | `754fb05b83a5ebe5bd8d1b6853261c8cbd80ccd2783a433595f7a22754b286d3` |
| `resource/task/taskComplete.swf` | 3335 | `fb897c0a26b23081086d06da736abdec5fd923f8224c727fbca0f1880dccc493` |
