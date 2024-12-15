Code coverage for Projectdirectory-selt 2024 team 007 

![loading](./assets/0.13.1/loading.gif)

Generated 2024-12-15T02:44:20-06:00

All Files ( 88.93% covered at 27.27 hits/line )
-----------------------------------------------

**23** files in total.

**723** relevant lines, **643** lines covered and **80** lines missed. ( 88.93% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/controllers/application_controller.rb](#3054601ae90c64d5eb7eb5d5899fc924b6d48aeb "app/controllers/application_controller.rb") | 96.15 % | 58  | 26  | 25  | 1   | 146.08 |
| [app/controllers/friends_controller.rb](#5fa45d3cdc8ee20f06b1200f92b717b04dd60480 "app/controllers/friends_controller.rb") | 98.08 % | 111 | 52  | 51  | 1   | 3.98 |
| [app/controllers/games_controller.rb](#6c2016a818a733352612f42156ee5e21ebfc3c1f "app/controllers/games_controller.rb") | 78.35 % | 627 | 254 | 199 | 55  | 3.49 |
| [app/controllers/landing_controller.rb](#119a1008d8dccee1d688bd9accf5b46e40cfd0a5 "app/controllers/landing_controller.rb") | 100.00 % | 6   | 4   | 4   | 0   | 52.00 |
| [app/controllers/legal\_compliance\_controller.rb](#91fccd4b119a9914f385b77a6a8a44fcbfbc741d "app/controllers/legal_compliance_controller.rb") | 100.00 % | 7   | 4   | 4   | 0   | 2.00 |
| [app/controllers/password\_resets\_controller.rb](#b4b6e793f67c3e4ddfb29eb674f2d57a2d32e248 "app/controllers/password_resets_controller.rb") | 88.24 % | 104 | 51  | 45  | 6   | 2.73 |
| [app/controllers/sessions_controller.rb](#c5c48e2519181fe5f39ee4ab03fa3de86e4bd12a "app/controllers/sessions_controller.rb") | 86.84 % | 78  | 38  | 33  | 5   | 14.68 |
| [app/controllers/settings_controller.rb](#98dd041d02a28efc9013025a19c38cb725c4ba0f "app/controllers/settings_controller.rb") | 98.21 % | 126 | 56  | 55  | 1   | 3.98 |
| [app/controllers/static\_pages\_controller.rb](#04c20aaff149d1e3b50de8756a5f88a5bee90e25 "app/controllers/static_pages_controller.rb") | 100.00 % | 4   | 2   | 2   | 0   | 1.00 |
| [app/controllers/store\_items\_controller.rb](#20614d6c8902d6b4fd40f896f163127ad7d9290c "app/controllers/store_items_controller.rb") | 95.92 % | 116 | 49  | 47  | 2   | 8.06 |
| [app/controllers/users_controller.rb](#6e3007a491d088606f9d5d4339d42a10a7bd4ebd "app/controllers/users_controller.rb") | 85.19 % | 61  | 27  | 23  | 4   | 2.52 |
| [app/mailers/application_mailer.rb](#2ee34faea5393b07a9650ac197cb47a9dbaa2e48 "app/mailers/application_mailer.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/mailers/user_mailer.rb](#a91d6123fc2e948cfd1a097097157e5dac146125 "app/mailers/user_mailer.rb") | 100.00 % | 8   | 5   | 5   | 0   | 2.00 |
| [app/models/application_record.rb](#15ba362793fa02c4ccd037696e54bc17112cc2d3 "app/models/application_record.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/billing_method.rb](#b6b479c1fba3b494ef439ef2bdba40a8f552d35a "app/models/billing_method.rb") | 100.00 % | 22  | 11  | 11  | 0   | 6.64 |
| [app/models/friendship.rb](#6fc475a978f447d9e9a0f2f415b88ba903e35e8f "app/models/friendship.rb") | 100.00 % | 10  | 6   | 6   | 0   | 2.33 |
| [app/models/game.rb](#fa0dc08fc2c1b916af991e66f8ab65092323068d "app/models/game.rb") | 97.37 % | 203 | 38  | 37  | 1   | 258.45 |
| [app/models/game_user.rb](#d9f1d0178dafbb59d52ad426de82b3c6445a00a9 "app/models/game_user.rb") | 90.00 % | 17  | 10  | 9   | 1   | 14.50 |
| [app/models/order.rb](#7a97167470e113afd78d6651b32144b73f581d03 "app/models/order.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/store_item.rb](#f66aa9b9d933e72204ef65ff184fe43d807e973f "app/models/store_item.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/models/tile.rb](#1fe00fda1e26a065cae76a23a64512343f149582 "app/models/tile.rb") | 100.00 % | 11  | 6   | 6   | 0   | 2.00 |
| [app/models/user.rb](#eb2c787c67677a09ecd4e88a7b3269596f1f0c8f "app/models/user.rb") | 95.77 % | 137 | 71  | 68  | 3   | 43.99 |
| [app/models/user\_store\_item.rb](#0e6cb989072003caf73c7b017e33215df07cc860 "app/models/user_store_item.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |

Controllers ( 86.68% covered at 11.53 hits/line )
-------------------------------------------------

**11** files in total.

**563** relevant lines, **488** lines covered and **75** lines missed. ( 86.68% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/controllers/application_controller.rb](#3054601ae90c64d5eb7eb5d5899fc924b6d48aeb "app/controllers/application_controller.rb") | 96.15 % | 58  | 26  | 25  | 1   | 146.08 |
| [app/controllers/friends_controller.rb](#5fa45d3cdc8ee20f06b1200f92b717b04dd60480 "app/controllers/friends_controller.rb") | 98.08 % | 111 | 52  | 51  | 1   | 3.98 |
| [app/controllers/games_controller.rb](#6c2016a818a733352612f42156ee5e21ebfc3c1f "app/controllers/games_controller.rb") | 78.35 % | 627 | 254 | 199 | 55  | 3.49 |
| [app/controllers/landing_controller.rb](#119a1008d8dccee1d688bd9accf5b46e40cfd0a5 "app/controllers/landing_controller.rb") | 100.00 % | 6   | 4   | 4   | 0   | 52.00 |
| [app/controllers/legal\_compliance\_controller.rb](#91fccd4b119a9914f385b77a6a8a44fcbfbc741d "app/controllers/legal_compliance_controller.rb") | 100.00 % | 7   | 4   | 4   | 0   | 2.00 |
| [app/controllers/password\_resets\_controller.rb](#b4b6e793f67c3e4ddfb29eb674f2d57a2d32e248 "app/controllers/password_resets_controller.rb") | 88.24 % | 104 | 51  | 45  | 6   | 2.73 |
| [app/controllers/sessions_controller.rb](#c5c48e2519181fe5f39ee4ab03fa3de86e4bd12a "app/controllers/sessions_controller.rb") | 86.84 % | 78  | 38  | 33  | 5   | 14.68 |
| [app/controllers/settings_controller.rb](#98dd041d02a28efc9013025a19c38cb725c4ba0f "app/controllers/settings_controller.rb") | 98.21 % | 126 | 56  | 55  | 1   | 3.98 |
| [app/controllers/static\_pages\_controller.rb](#04c20aaff149d1e3b50de8756a5f88a5bee90e25 "app/controllers/static_pages_controller.rb") | 100.00 % | 4   | 2   | 2   | 0   | 1.00 |
| [app/controllers/store\_items\_controller.rb](#20614d6c8902d6b4fd40f896f163127ad7d9290c "app/controllers/store_items_controller.rb") | 95.92 % | 116 | 49  | 47  | 2   | 8.06 |
| [app/controllers/users_controller.rb](#6e3007a491d088606f9d5d4339d42a10a7bd4ebd "app/controllers/users_controller.rb") | 85.19 % | 61  | 27  | 23  | 4   | 2.52 |

Channels ( 100.0% covered at 0.0 hits/line )
--------------------------------------------

**0** files in total.

**0** relevant lines, **0** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |

Models ( 96.71% covered at 86.89 hits/line )
--------------------------------------------

**10** files in total.

**152** relevant lines, **147** lines covered and **5** lines missed. ( 96.71% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/models/application_record.rb](#15ba362793fa02c4ccd037696e54bc17112cc2d3 "app/models/application_record.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/billing_method.rb](#b6b479c1fba3b494ef439ef2bdba40a8f552d35a "app/models/billing_method.rb") | 100.00 % | 22  | 11  | 11  | 0   | 6.64 |
| [app/models/friendship.rb](#6fc475a978f447d9e9a0f2f415b88ba903e35e8f "app/models/friendship.rb") | 100.00 % | 10  | 6   | 6   | 0   | 2.33 |
| [app/models/game.rb](#fa0dc08fc2c1b916af991e66f8ab65092323068d "app/models/game.rb") | 97.37 % | 203 | 38  | 37  | 1   | 258.45 |
| [app/models/game_user.rb](#d9f1d0178dafbb59d52ad426de82b3c6445a00a9 "app/models/game_user.rb") | 90.00 % | 17  | 10  | 9   | 1   | 14.50 |
| [app/models/order.rb](#7a97167470e113afd78d6651b32144b73f581d03 "app/models/order.rb") | 100.00 % | 3   | 2   | 2   | 0   | 2.00 |
| [app/models/store_item.rb](#f66aa9b9d933e72204ef65ff184fe43d807e973f "app/models/store_item.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/models/tile.rb](#1fe00fda1e26a065cae76a23a64512343f149582 "app/models/tile.rb") | 100.00 % | 11  | 6   | 6   | 0   | 2.00 |
| [app/models/user.rb](#eb2c787c67677a09ecd4e88a7b3269596f1f0c8f "app/models/user.rb") | 95.77 % | 137 | 71  | 68  | 3   | 43.99 |
| [app/models/user\_store\_item.rb](#0e6cb989072003caf73c7b017e33215df07cc860 "app/models/user_store_item.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |

Mailers ( 100.0% covered at 2.0 hits/line )
-------------------------------------------

**2** files in total.

**8** relevant lines, **8** lines covered and **0** lines missed. ( 100.0% )

| File | % covered | Lines | Relevant Lines | Lines covered | Lines missed | Avg. Hits / Line |
| --- | --- | --- | --- | --- | --- | --- |
| [app/mailers/application_mailer.rb](#2ee34faea5393b07a9650ac197cb47a9dbaa2e48 "app/mailers/application_mailer.rb") | 100.00 % | 4   | 3   | 3   | 0   | 2.00 |
| [app/mailers/user_mailer.rb](#a91d6123fc2e948cfd1a097097157e5dac146125 "app/mailers/user_mailer.rb") | 100.00 % | 8   | 5   | 5   | 0   | 2.00 |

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

