```
{
    entities: {
        users: {
            // There may be different information for each user depending on how the current user has interacted with them
            // Similar to the AA example, 1 is the current user, so will be the only one that has "email" in their state
            1: {
                id: 1,
                email: "lena@germanshepherd.net",
                username: "lele",
                first_name: "Lena",
                last_name: "Knight",
                short_bio: "best dog ever",
                pronouns: "she/her"
            },
            // When the current user sees or saves another user's pin without navigating to their profile, they would only see this data
            2: {
                id: 2,
                first_name: "Mattis",
                last_name: "Baker"
            },
            // When the current user navigates to another user's profile, they would see this data (note: email is not included!)
            3: {
                id: 3,
                username: "starky",
                first_name: "Stark",
                last_name: "Chopra",
                short_bio: "huskies rule!",
                pronouns: "he/him"
            }
        },
        boards: {
            1: {
                id: 1,
                owner_id: 2,
                name: "Favorite toys",
                description: "please can i have these???",
                private: false // for boards owned by anyone other than the current user, only those where private: false will be included in the state
            },
            2: {
                id: 2,
                owner_id: 1,
                name: "Pranks to play on owners",
                description: "they'll learn to not skip my walk when it's raining",
                private: true
            }
        },
        pins: {
            1: {
                id: 1,
                owner_id: 3,
                title: "Fire Hydrant",
                alt_text: "",
                image_url: "https://static.athome.com/images/w_800,h_800,c_pad,f_auto,fl_lossy,q_auto/v1632314537/p/124263178/21.25in.-resin-fire-hydrant.jpg"
            }
        },
        boards_pins: {
            1: {
                id: 1,
                pin_id: 1,
                board_id: 2
            },
            2: {
                id: 2,
                pin_id: 1,
                board_id: 1
            }
        },
        follows: {
            1: {
                id: 1,
                follower_id: 3,
                follow_type: "users",
                follow_id: 1
            },
            2: {
                id: 2,
                follower_id: 1,
                follow_type: "boards",
                follow_id: 1
            }
        }
    },
    ui: {
        modal: false, // will be set to modal class if modal is being displayed
        night_mode: false // allows user to toggle color scheme
    },
    session: {
        currentUserId: 1
    },
    errors: {
        session: ["Sorry, these credentials do not match an existing account"],
        users: ["Please do not update the demo user"],
        pins: ["Title cannot be blank"],
        boards: ["Please enter a name for this board."]
    }
}
```