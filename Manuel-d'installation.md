`Install Truffle globally.`

`npm install -g truffle`
Download the box. This also takes care of installing the necessary dependencies.

`truffle unbox pet-shop`
Run the development console.

``truffle develop``

Compile and migrate the smart contracts.

`compile`
`migrate`

Run the liteserver development server (outside the development console) for front-end hot reloading. Smart contract changes must be manually recompiled and migrated.

// Serves the front-end on http://localhost:3000
`npm run dev`