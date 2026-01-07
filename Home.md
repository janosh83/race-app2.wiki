## Known bugs
- [ ] signed-races api is accessed even when at login page, which is not really needed. It make sense only when logged in.
- [ ] auto reversion to login page is not working at cloud

## Next steps of development:
TODO:
- [x] Sending emails from the app (new user, updated password etc.)
* * [ ] handle exceptions during sending email auth.py #400
* * [ ] how to setup outgoing address
- [ ] Design some better way how to validate user/api input data
- [ ] Implement some checks if picture comming with the visit is taken close to the checkpoint
- [ ] Better integration of Swagger API documentation (maybe switch it off in production)
- [ ] Implement some tests for front end

### Documentattion
- [ ] Generate some better notes and examples how to run it in dev and prod

### Frontend
- [ ] test auto rerouting to login page (it may not be required from login page and password recovery page)
- [ ] It needs to submit login upon hitting enter

### Backend
- [ ] Implement some error logging

### Deployment
- [ ] setup persistent storing of uploaaded images

### Roadly
- [ ] Connect the app with Stripe pluging to create user
- [ ] Internalization to multiple languages
- [ ] Store logging time constraints into registration to support Roadly

## Completed
### Fixed bugs
- [x] when there is no active race selected Standing is still displayed in menu
- [x] tasks and checkpoints are still displayed aven after end of showing

### Features
- [x] Deploy app to the cloud
- [x] Implement some better way how to create addresses for backend requests
- [x] Logging visit with picture
- [x] Computation of results
- [x] Implement support for logging checkpoints and visist just for limited time.
- [x] Implement support for race categories
- [x] Figure out the way how to deal with logging timeout. It requires some overall handler to redirect user back to loggin page
- [x] Front-end: better and smarter handling of active races
- [x] Admin interface - initial version
    - [x] see results and details of logged visits
    - [x] import and modification of race data (races, teams, checkpoints and tasks)
- [x] Front-end: make it look better
- [x] Front-end: Logging visit with picture
- [x] Restoration of forgotten password, user change of the password
- [x] Adding support for tasks
- [x] Fix backend tests
- [x] admin: rearange registrations page to better use space, test it and finally implement sending emails to all registred users with name and password setting
- [x] Fix documentation comment in backend