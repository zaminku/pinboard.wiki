```javascript
{
	entities: {
		users: {
			1: {
                    		id: 1,
                    		email: "bob123@gmail.com",
				username: "bob123",
                    		firstName: "Bob",
                    		lastName: "Johnson",
                		gender: "male",
                    		bio: "I like basketball",
                    		pins: [1, 2],
                    		boards: [1]
				},
                	2: {
                    		id: 2,
                    		email: "sally123@gmail.com",
				username: "sally1990",
                    		firstName: "Sally",
                    		lastName: "Clarkson",
                		gender: "female",
                    		bio: "I like cars",
                    		boards: [2],
                    		pins: [3],
			}
		},
        	pins: {
            		1: {
                		id: 1,
                		user_id: 1,
                		title: "Hakeem Olajuwon",
                		description: "The Dream Shake",
                		url: "www.google.com/hakeem.img"
            		}, 
            		2: {
                		id: 2,
                		user_id: 1,
                		title: "Yao Ming",
                		description: "Blocking Shaq",
                		url: "www.google.com/yao_ming.img"
            		},
            		3: {
                		id: 3,
                		user_id: 2,
                		title: "Car Meet",
                		description: "Coffee and Cars",
                		url: "www.google.com/car_meet.img"
            		}
       	 	},
        	boards: {
            		1: {
               			id: 1,
                		user_id: 1,
                		title: "Basketball",
                		pins: [1, 2] 
            		},
            		2: {
                		id: 2,
                		user_id: 2,
                		title: "Cars",
                		pins: [3]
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
	ui: { 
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