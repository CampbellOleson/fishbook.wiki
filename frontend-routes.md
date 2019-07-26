Components tree is organized as follows:
* `Root`
     * `App`
       * `Navbar`
       * (Main component here)
       * `Footer`

The following routes, defined in `App`, will render components between NavBar and Footer.

* `/`
   * `splash` - when signed out
     * `create account` form component
     * `sign in` form component
   * `create post` form component
   * `feed index` - when signed in
     * `PostIndexItem`

* `/users/:user_id`
   * `UserProfileComponent`
   * `posts index` 
     * `PostIndexItem`

* `/users/:user_id/friends`
   * `user friends index`
     * `FriendIndexItem` - links to `UserProfileComponent`

* `/users/:user_id/requests`
   * `user friend requests modal component` - filtered on backend
     * `FriendRequestIndexItem` - has `accept` and `decline` buttons and link to `UserProfileComponent`


