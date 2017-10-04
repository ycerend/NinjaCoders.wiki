# Database Models

### User // new schema
    // ...
    ({
    id: ObjectID,
    username: {type: String, lowercase: true, unique: true, required: [true, "can't be blank"], match: [/^[a-zA-Z0-9]+$/, 'is invalid'], index: true},
    email: {type: String, lowercase: true, unique: true, required: [true, "can't be blank"], match: [/\S+@\S+\.\S+/, 'is invalid'], index: true},
    passhash: String,
    pass: String,
    age: Number,
    code:Schema.Types.Mixed,
    image: String,
    salt: String,
    types:[],
    courses:[{ type: Schema.Types.ObjectId, ref: 'Course' }],
    }, {timestamps: true})
    // ...
### Course // new schema
    // ...
    ({
    id: ObjectID,
    coursName: {type: String, required:true},
    description:String,
    traineeMtrl:[links],
    instructorMtrl:[links],
    quetions:[Question],
    answers:[Answer],
    Lectures:[Lecture]
    }, {timestamps: true})
    // ...
### Lecture // embedded
    // ...
    ({
    id: ObjectID,
    name: {type: String, required:true},
    video:link,
    description:String,
    traineeMtrl:[links],
    instructorMtrl:[links]
    }, {timestamps: true})
    // ...
### Comment // embedded
    // ...
    ({
    id: ObjectID,
    lecture: Lectrue,
    author: User,
    parent: Comment, 
    body: String,
    }, {timestamps: true})
    // ...
### Question //embedded
    // ...
    ({
    id: ObjectID,
    course: Course,
    author: User,
    body: String,
    }, {timestamps: true})
    // ...
### Answer // embedded
    // ...
    ({
    id: ObjectID,
    course: Course,
    question: Question,
    author: User,
    body: String,
    }, {timestamps: true})
    // ...

### code // new schema
    // ...
    ({
    id: ObjectID,
    courses: [Course],
    type: Question,
    createdBy: User
    }, {timestamps: true})
    // ...