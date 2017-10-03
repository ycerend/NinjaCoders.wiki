# Database Models

### User
    // ...
    ({
    username: {type: String, lowercase: true, unique: true, required: [true, "can't be blank"], match: [/^[a-zA-Z0-9]+$/, 'is invalid'], index: true},
    email: {type: String, lowercase: true, unique: true, required: [true, "can't be blank"], match: [/\S+@\S+\.\S+/, 'is invalid'], index: true},
    passhash: String,
    pass: String,
    image: String,
    salt: String,
    types:[],
    courses:[{ type: Schema.Types.ObjectId, ref: 'Course' }],
    }, {timestamps: true})
    // ...