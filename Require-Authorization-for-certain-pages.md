in order to require being logged in for your ROUTE, add this line to the authRoute.js file
`router.get('/account', isLoggedIn);`

except the word "account" will be the name of your route
and then in routes/index.js, underneath this line:
`router.use(require('./authRoute'));`
add in your route handler, which will look like this:
`router.use("/account", (req, res, next)=>{
  res.render("account", req.user);
});`
except the word "account" will be the name of your route instead (edite