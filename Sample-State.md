```javascript
{
	entities: {
		users: {
			1: {
                    		id: 1,
                    		email: "bob123@gmail.com",
				username: "bob123",
                    		firstName: "Bob",
                    		lastName: "Johnson"
				},
                	2: {
                    		id: 2,
                    		email: "sally123@gmail.com",
				username: "sally1990",
                    		firstName: "Sally",
                    		lastName: "Clarkson"
			}
		},
        	pins: {
            		1: {
                		id: 1,
                		user_id: 1,
                		title: "Hakeem Olajuwon"
            		}, 
            		2: {
                		id: 2,
                		user_id: 1,
                		title: "Yao Ming"
            		},
            		3: {
                		id: 3,
                		user_id: 2,
                		title: "Car Meet"
            		}
       	 	},
        	boards: {
            		1: {
               			id: 1,
                		user_id: 1,
                		title: "Basketball",
                		pins: [1, 2] //this is not in my schema, is this correct?
            		},
            		2: {
                		id: 2,
                		user_id: 2,
                		title: "Cars",
                		pins: [3] //this is not in my schema, is this correct to write this?
            		}
        	},
        	followings: {
            		1: {
                		id: 1,
                		user_id: 1,
                		follower_id: 2
            		}
        	}
	},
		ui: { //unsure about ui slice of state
        		modal: "login",
        		loading: true/false
    		},
    		errors: {
        		login: ["Invalid username or password"],
        		signup: ["Full name cannot be blank", "You missed a spot! Don't forget to add your email.", "Your password is too short! You need 6+ characters.", "Help us protect you by providing your age"],
        		pins: ["Title cannot be blank"]
    		},
    		session: {
        		currentUserId: 1
    		}
}