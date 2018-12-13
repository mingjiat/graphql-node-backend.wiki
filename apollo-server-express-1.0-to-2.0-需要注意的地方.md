### apollo-server-express 2.0
- 将`graphqlExpress`和`graphiqlExpress`的功能包含在`ApolloServer`内
- 使用`gql`来构建schema，不再需要`graphql-tools`库的`makeExecutableSchema`
- 不再需要`body-parser`库
- 需要将express()添加为`ApolloServer`的中间件
```js
const resolvers = require('./resolvers')
const { gql, ApolloServer } = require('apollo-server-express')

const typeDefs = gql`
  type User {
    id: Int!
    name: String!
  }
  
  type Query {
    getUserById(id: Int!): User
`

const schema = new ApolloServer({
  typeDefs,
  resolvers,
})

module.exports = schema
```
```js
const app = express()
schema.applyMiddleware({ app })
```