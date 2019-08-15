# QuestMode
Test scenarios for QuestMode:

### Test 1
1. Start app
2. Click the "_Állomás_" button
3. Test the input filed: only spaces, no value, etc. - you should get an error popup if entry field is empty
4. Click "_Mentés_" button - you should see a confirmation popup

### Test 2
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Set "_Craft 1 kezdete_" to correct values
3. Click "_Mentés_" at the navbar
4. Click "+" on the screen, and test a flow, give points, receive rating, etc. - you should se a slider with points, a confirm pop up, a rating page then a QR Code
5. Repeat step 2-4 until you checked all the point ranges in every timespan

### Test 3
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Click "_Állomás átlag_" button - you should see a QR code

### Test 4
0. Do Test 1
1. You have to test this at X:59 - change your phones local time for this
2. Click "+" button
3. Wait until X+1:00
4. Click refresh button on navbar
5. Repeat step 2 - you should see a new point range

## QuestMode - Settings
Test scenarios for QuestMode's Settings:

### Test 5
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Change the input fields values
3. Click "_Mentés_" at the navbar - you should automatically navigated back to the main page
4. Repeat step 1 - you should see the settings fields with the new values

### Test 6
0. Do Test 5
1. Click "_Alaphelyzet_" button - you should see a confirmation pop up
2. Click "_Igen_" - you should see that the settings is reseted to default values

### Test 7
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Click "_Profil törlése_" button - you should see a confirmation pop up
3. Click "_Igen_" - you should navigated back to the mode selection screen

### Test 8
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Click "_Támogatás_" button - your default browser should open with a PayPal.me page
3. Send me money - watch me smile

