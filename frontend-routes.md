Components tree is organized as follows:
* `Root`
     * `App`
       * `Navbar`
       * (Main component here)
       * `Footer`

The following routes, defined in `App`, will render components between NavBar and Footer.

* `/`
   * `splash` - when signed out
   * `post form`
   * `feed index` - when signed in
     * `feed index item`

* `/login`
   * `session form`

* `/signup`
   * `new user form`

* `/users/:user_id`
   * `user profile component`
   * `posts index` 
     * `posts index item`

* `/users/:user_id/friends`
   * `user friends index`

* `/users/:user_id/requests`
   * `user friend requests modal component` - filtered on backend


