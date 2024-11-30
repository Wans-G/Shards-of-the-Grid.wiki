Code coverage for Projectdirectory-selt 2024 team 007 

![loading](./assets/0.13.1/loading.gif)

Generated 2024-11-29T21:03:28-06:00

All Files ( 92.97% covered at 34.09 hits/line )
-----------------------------------------------

**18** files in total.

**427** relevant lines, **397** lines covered and **30** lines missed. ( 92.97% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/controllers/application_controller.rb](#6ef8f3a99419226b38bde2c8bc7430fde1462718 "app/controllers/application_controller.rb") | 96.15 % | 42  | 26  | 25  | 1   | 116.12 |
| [app/controllers/friends_controller.rb](#1cb4d91535fa4030424b3abfa2df9192801211b5 "app/controllers/friends_controller.rb") | 84.78 % | 82  | 46  | 39  | 7   | 3.74 |
| [app/controllers/games_controller.rb](#ce0d3b5be50397ddb01487ac5bd47c79f666e264 "app/controllers/games_controller.rb") | 100.00 % | 111 | 62  | 62  | 0   | 6.40 |
| [app/controllers/landing_controller.rb](#67b4b206110fb3d10fedbeff3ef4f402f0d81851 "app/controllers/landing_controller.rb") | 100.00 % | 6   | 4   | 4   | 0   | 42.50 |
| [app/controllers/password\_resets\_controller.rb](#9456e8c045d480659b6d2e4dd57bfc0405a06cc4 "app/controllers/password_resets_controller.rb") | 78.43 % | 88  | 51  | 40  | 11  | 1.33 |
| [app/controllers/sessions_controller.rb](#c27b2737d9822e80345b756dd3595fb9eb2e7177 "app/controllers/sessions_controller.rb") | 90.63 % | 48  | 32  | 29  | 3   | 11.16 |
| [app/controllers/settings_controller.rb](#d4a947c9ef965e78fe70c18709b83d2969db6476 "app/controllers/settings_controller.rb") | 100.00 % | 66  | 32  | 32  | 0   | 3.44 |
| [app/controllers/store\_items\_controller.rb](#ddb7962c5a47a131e38cd8dced0fbab0f2ca69b8 "app/controllers/store_items_controller.rb") | 100.00 % | 31  | 17  | 17  | 0   | 4.18 |
| [app/controllers/users_controller.rb](#d574cdf84e2fd0fb9bb6bc570d5d4040c8d38f1f "app/controllers/users_controller.rb") | 85.19 % | 45  | 27  | 23  | 4   | 2.52 |
| [app/mailers/application_mailer.rb](#38c4c1c941f48cc1abe8d8a1be4fceb493352a52 "app/mailers/application_mailer.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/mailers/user_mailer.rb](#d36dbcfbcf83fcb0c9a0c2e513f86f3dd4622a0d "app/mailers/user_mailer.rb") | 100.00 % | 8   | 5   | 5   | 0   | 2.00 |
| [app/models/application_record.rb](#2910573dbde83eefa228281ba03d75296bd2fcd8 "app/models/application_record.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/friendship.rb](#65a9f972b08291bfb069c0bfa5a447425d5911c4 "app/models/friendship.rb") | 100.00 % | 10  | 6   | 6   | 0   | 2.33 |
| [app/models/game.rb](#74a92a2bdce0f0509d27c1a840ecebac2ed24958 "app/models/game.rb") | 96.88 % | 65  | 32  | 31  | 1   | 230.38 |
| [app/models/game_user.rb](#ce6b4bdaedeb1530053b230b56e1d1e11adfc38a "app/models/game_user.rb") | 90.00 % | 17  | 10  | 9   | 1   | 12.90 |
| [app/models/store_item.rb](#23d80ae69622713f29bae0b8f100f3bbd6c4e672 "app/models/store_item.rb") | 85.71 % | 30  | 14  | 12  | 2   | 11.50 |
| [app/models/tile.rb](#21a553e1385d506e226fe12142015357e0201564 "app/models/tile.rb") | 100.00 % | 11  | 6   | 6   | 0   | 2.00 |
| [app/models/user.rb](#3842c794c04871177e923277d8f88989674a074a "app/models/user.rb") | 100.00 % | 97  | 52  | 52  | 0   | 46.48 |

Controllers ( 91.25% covered at 14.92 hits/line )
-------------------------------------------------

**9** files in total.

**297** relevant lines, **271** lines covered and **26** lines missed. ( 91.25% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/controllers/application_controller.rb](#6ef8f3a99419226b38bde2c8bc7430fde1462718 "app/controllers/application_controller.rb") | 96.15 % | 42  | 26  | 25  | 1   | 116.12 |
| [app/controllers/friends_controller.rb](#1cb4d91535fa4030424b3abfa2df9192801211b5 "app/controllers/friends_controller.rb") | 84.78 % | 82  | 46  | 39  | 7   | 3.74 |
| [app/controllers/games_controller.rb](#ce0d3b5be50397ddb01487ac5bd47c79f666e264 "app/controllers/games_controller.rb") | 100.00 % | 111 | 62  | 62  | 0   | 6.40 |
| [app/controllers/landing_controller.rb](#67b4b206110fb3d10fedbeff3ef4f402f0d81851 "app/controllers/landing_controller.rb") | 100.00 % | 6   | 4   | 4   | 0   | 42.50 |
| [app/controllers/password\_resets\_controller.rb](#9456e8c045d480659b6d2e4dd57bfc0405a06cc4 "app/controllers/password_resets_controller.rb") | 78.43 % | 88  | 51  | 40  | 11  | 1.33 |
| [app/controllers/sessions_controller.rb](#c27b2737d9822e80345b756dd3595fb9eb2e7177 "app/controllers/sessions_controller.rb") | 90.63 % | 48  | 32  | 29  | 3   | 11.16 |
| [app/controllers/settings_controller.rb](#d4a947c9ef965e78fe70c18709b83d2969db6476 "app/controllers/settings_controller.rb") | 100.00 % | 66  | 32  | 32  | 0   | 3.44 |
| [app/controllers/store\_items\_controller.rb](#ddb7962c5a47a131e38cd8dced0fbab0f2ca69b8 "app/controllers/store_items_controller.rb") | 100.00 % | 31  | 17  | 17  | 0   | 4.18 |
| [app/controllers/users_controller.rb](#d574cdf84e2fd0fb9bb6bc570d5d4040c8d38f1f "app/controllers/users_controller.rb") | 85.19 % | 45  | 27  | 23  | 4   | 2.52 |

Channels ( 100.0% covered at 0.0 hits/line )
--------------------------------------------

**0** files in total.

**0** relevant lines, **0** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |

Models ( 96.72% covered at 82.86 hits/line )
--------------------------------------------

**7** files in total.

**122** relevant lines, **118** lines covered and **4** lines missed. ( 96.72% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/models/application_record.rb](#2910573dbde83eefa228281ba03d75296bd2fcd8 "app/models/application_record.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/friendship.rb](#65a9f972b08291bfb069c0bfa5a447425d5911c4 "app/models/friendship.rb") | 100.00 % | 10  | 6   | 6   | 0   | 2.33 |
| [app/models/game.rb](#74a92a2bdce0f0509d27c1a840ecebac2ed24958 "app/models/game.rb") | 96.88 % | 65  | 32  | 31  | 1   | 230.38 |
| [app/models/game_user.rb](#ce6b4bdaedeb1530053b230b56e1d1e11adfc38a "app/models/game_user.rb") | 90.00 % | 17  | 10  | 9   | 1   | 12.90 |
| [app/models/store_item.rb](#23d80ae69622713f29bae0b8f100f3bbd6c4e672 "app/models/store_item.rb") | 85.71 % | 30  | 14  | 12  | 2   | 11.50 |
| [app/models/tile.rb](#21a553e1385d506e226fe12142015357e0201564 "app/models/tile.rb") | 100.00 % | 11  | 6   | 6   | 0   | 2.00 |
| [app/models/user.rb](#3842c794c04871177e923277d8f88989674a074a "app/models/user.rb") | 100.00 % | 97  | 52  | 52  | 0   | 46.48 |

Mailers ( 100.0% covered at 2.0 hits/line )
-------------------------------------------

**2** files in total.

**8** relevant lines, **8** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/mailers/application_mailer.rb](#38c4c1c941f48cc1abe8d8a1be4fceb493352a52 "app/mailers/application_mailer.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/mailers/user_mailer.rb](#d36dbcfbcf83fcb0c9a0c2e513f86f3dd4622a0d "app/mailers/user_mailer.rb") | 100.00 % | 8   | 5   | 5   | 0   | 2.00 |

Helpers ( 100.0% covered at 0.0 hits/line )
-------------------------------------------

**0** files in total.

**0** relevant lines, **0** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |

Jobs ( 100.0% covered at 0.0 hits/line )
----------------------------------------

**0** files in total.

**0** relevant lines, **0** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |

Libraries ( 100.0% covered at 0.0 hits/line )
---------------------------------------------

**0** files in total.

**0** relevant lines, **0** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |

Generated by [simplecov](https://github.com/simplecov-ruby/simplecov) v0.22.0 and simplecov-html v0.13.1  
using Cucumber Features, RSpec
