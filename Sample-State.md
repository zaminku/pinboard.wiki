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
                		pins: [1, 2] (this is not in my schema, is this correct?)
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
		}
	}