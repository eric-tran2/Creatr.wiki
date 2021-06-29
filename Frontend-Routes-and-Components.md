# Frontend Routes
* Root
     * App 
         * Navigation Bar
         * Main
         * Footer Navigation Bar 
## When not logged in
* `/` 
    * Splash
    * Search 
    * Home (refreshes the page and should cycle out a new photo)(_transition_) 
* `/login`
    * Log In Form (redirects to new page for login in/ pop up for login credentials)
* `/signup`
    * Sign Up Form (redirects to new page for signing up)
## When logged in
* `/user/:id`
   * User's profile
* `/photos`
   * User's photos
* `/albums`
   * User's albums
* `/photos/:id`
   * User's photo
* `/photos/:new`
   * Upload new photo






