# SUSA - Instructions for proper production release testing

Please use only material that you would like the customer to see.

This means that the texts visible on the pages are truthful and "production-ready" images are uploaded to the media library.

#### Preparing the testing environment
- [ ] Create a new survey
- [ ] `Return to home screen` is set to small amount e.g. 10 seconds for more pleasant testing
- [ ] Add 3 pages to the new survey
    - [ ] First page has `Valinta` type question
        - [ ] Question has multiple answer options, some of which have line breaks and some do not
        - [ ] `Show button` is turned off
    - [ ] Second page has `Monivalinta` type question
        - [ ] Question has multiple answer options, some of which have line breaks and some do not
        - [ ] `Show button` is turned on
    - [ ] Third page does not have a question
        - [ ] Header has text on multiple lines
        - [ ] Paragraph has text on multiple lines
        - [ ] `Show button` is turned on
- [ ] A background image is chosen for one page
- [ ] The background is set to Green for one page
- [ ] The background is set to White for one page
- [ ] A new image file is uploaded to the media library
- [ ] The survey is published to the test device

#### Testing

- [ ] Ensure that the survey appears on the device the same way as in the management portal
- [ ] Ensure that the new survey has no responses
    - [ ] In the database
    - [ ] In the management portal
- [ ] Complete the survey for the 1st time
    - [ ] On the first page
        - [ ] Select an answer option
    - [ ] On the second page
        - [ ] Select one answer option
    - [ ] On the third page
        - [ ] Ensure that the survey returns to the start screen automatically after the set time
- [ ] Check that the responses are displayed correctly and in the correct quantity
    - [ ] In the database (response creation time `createdat` should be the time of response, `answerkey` should be `NULL`)
    - [ ] In the management portal
- **It is advisable to wait a moment between responses to make it easier to review the response times**
- [ ] Complete the survey for the 2nd time
    - [ ] On the first page
        - [ ] Select an answer option
    - [ ] On the second page
        - [ ] Select multiple answer options
    - [ ] On the third page
        - [ ] Ensure that the device returns to the start screen by pressing a button
- [ ] Check that the responses are displayed correctly and in the correct quantity
    - [ ] In the database (response creation time `createdat` should be the time of response, `answerkey` should be `NULL`)
    - [ ] In the management portal
- **It is advisable to wait a moment between responses to make it easier to review the response times**
- [ ] Remove the device from the network
    - [ ] Navigate to the device settings with the remote control and disable WiFi
    - [ ] If desired, you can view the device logs using a network cable (see )
- [ ] Complete the survey for the 3rd time
    - [ ] On the first page
        - [ ] Select an answer option
    - [ ] On the second page
        - [ ] Select an answer option
    - [ ] On the third page
        - [ ] Ensure that the device returns to the start screen by pressing a button
- [ ] Complete the survey for the 4th time
    - [ ] On the first page
        - [ ] Select an answer option
    - [ ] On the second page
        - [ ] Select multiple answer options
    - [ ] On the third page
        - [ ] Ensure that the device returns to the start screen by pressing a button
- [ ] Reconnect the device to the network
- **The device will attempt to send the responses to the server in the background**
- [ ] Check that the responses are displayed correctly and in the correct quantity
    - [ ] In the database (response creation time `createdat` should be the time of response, `answerkey` should be `device_id-page_id-response_id_in_device_db`)
    - [ ] In the management portal

#### Helpful SQL snippets
```sql
-- List the answers `createdat` and `answerkey` for the test survey
-- Replace `SURVEY_ID` with the actual test surveys ID
select pageanswer.createdat, pageanswer.answerkey
from pageanswer
join page on page.id = pageanswer.page_id
join survey on page.survey_id = survey.id
where survey.id = uuid_to_bin('SURVEY_ID');
```