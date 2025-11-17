## Next steps of development:
In progress:
- [ ] Front-end: make it look better
- [ ] Front-end: Logging visit with picture

TODO:
- [ ] Design some better way how to validate user/api input data
- [ ] Implement some error logging
- [ ] Admin interface
    - [ ] see results and details of logged visits
    - [ ] import and modification of race data (races, teams, checkpoints and tasks)
- [ ] Implement some checks if picture comming with the visit is taken close to the checkpoint
- [ ] Better integration of Swagger API documentation (maybe switch it off in production)
- [ ] Addig support for tasks
- [ ] Restoration of forgotten password, user change of the password
- [ ] Sending emails from the app (new user, updated password etc.)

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