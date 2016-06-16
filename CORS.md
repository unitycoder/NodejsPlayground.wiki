// add headers inside routes, or try CORS package..

`app.route('/something')...`

        `res.header('Access-Control-Allow-Origin', '*'); `
        `res.header('Access-Control-Allow-Methods', 'GET, POST');`
        `res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept');`
        `return res.send(200);`
`});`
