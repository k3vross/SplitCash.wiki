* `Root'
     * `App`
          * `NavBar`
          * (main component goes here)

The following routes, defined in App, will render components under `NavBar` 

* `/`
     * `Splash`

* `/login`
     * `SessionForm`

* `/signup`
     * `SessionForm`

* `/bills`
     * `billsIndex`
          * `billsIndexItem`
              * `billDetail`
                  * `comment`

* `/friends`
     * `friendsIndex`
          * `friendsIndexItem`


* `friends/:id`
     * `billsIndex`
          * `billsIndexItem`
               * `billDetail`
                    * `comment`
