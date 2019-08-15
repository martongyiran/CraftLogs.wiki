# QuestMode
Test scenarios for QuestMode:

## Test 1
1. Start app
2. Click the "_Állomás_" button
3. Test the input filed: only spaces, no value, etc. - you should get an error popup if entry field is empty
4. Click "_Mentés_" button - you should see a confirmation popup

## Test 2
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Set "_Craft 1 kezdete_" to correct values
3. Click "_Mentés_" at the navbar
4. Click "+" on the screen, and test a flow, give points, receive rating, etc. - you should se a slider with points, a confirm pop up, a rating page then a QR Code
5. Repeat step 2-4 until you checked all the point ranges in every timespan

## Test 3
0. Do Test 1
1. Go to Settings - Gear icon on navbar
2. Click "_Állomás átlag_" button - you should see a QR code

## Test 4
0. Do Test 1
1. You have to test this at X:59
2. Click "+" button
3. Wait until X+1:00
4. Click refresh button on navbar
5. Repeat step 2 - you should see a new point range