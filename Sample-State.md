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
                display_name: "Lena Knight",
                pronouns: "she/her"
            },
            // When the current user views another user's pin, board, or profile, they can see this info
            2: {
                id: 2,
                display_name: "Mattis Baker",
                username: "mattis",
                short_bio: "bulldogs rule!",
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
                owner_id: 2,
                title: "Fire Hydrant",
                alt_text: "",
                photoUrl: "https://static.athome.com/images/w_800,h_800,c_pad,f_auto,fl_lossy,q_auto/v1632314537/p/124263178/21.25in.-resin-fire-hydrant.jpg"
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
                follower_id: 2,
                followable_type: "User",
                followable_id: 1
            },
            2: {
                id: 2,
                follower_id: 1,
                followable_type: "Board",
                followable_id: 1
            }
        }
    },
    ui: {
        notification: null, // set to a string like "user followed" or "pin deleted" to flash an appropriate notification message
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