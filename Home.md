## Next steps of development:
In progress:


TODO:

- [ ] Sending emails to user when it is added to the race
- [ ] Sending emails from the app (new user, updated password etc.)
* * [ ] handle exceptions during sending email auth.py #400
* * [x] sending emails may live in separate file. emails may use template system
* * [ ] how to setup outgoing address
- [ ] Design some better way how to validate user/api input data
- [ ] Implement some error logging
- [ ] Implement some checks if picture comming with the visit is taken close to the checkpoint
- [ ] Better integration of Swagger API documentation (maybe switch it off in production)
- [ ] Fix backend tests
- [ ] Implement some tests for front end

Documentattion:
- [ ] Fix documentation comment in backend
- [ ] Generate some better notes and examples how to run it in dev and prod

Roadly
- [ ] Connect the app with Stripe pluging to create user
- [ ] Internalization to multiple languages
- [ ] Store logging time constraints into registration to support Roadly

Already completed:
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