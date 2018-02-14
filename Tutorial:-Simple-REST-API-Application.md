# express-start Tutorial: Create a simple calculator app

In this tutorial, we would show you how the **express-start** boilerplate can be used to develop REST API application. We are going to develop a simple math calculator for doing some simple arithmetic operation i.e. addition, subtraction, multiply, and division. As we have explained the application framework on this page, we would create several functions in the service, controller, and interface. On each layer, you should initiate the javascript file with a function that returns an object containing the core functions we would create. The following snippet is an example function for the initialization.

```javascript
'use strict';

module.exports = function (TOOLS, MODULES, CONSTANTS) {
    return {};
};
```

## MathService
We would start the tutorial task from the service layer. We would create 4 functions that will do simple arithmetic operations for 2 integers. First, create a new javascript file named `MathService.js` in the service directory. This file should contain a function that returns an object containing 4 functions as follows:

- `addition`
- `subtraction`
- `multiply`
- `division`

Each function should have 3 parameters, i.e. `a` (first integer), `b` (second integer) and `callback` (callback function). The function should invoke callback function with null as the first parameter and an object containing result property that represents the appropriate arithmetic operation result. The final code of the service file should look like this:

```javascript
'use strict';

module.exports = function (TOOLS, MODULES, CONSTANTS) {
    return {
        /**
         * Get addition result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        addition: function (a, b, callback) {
            callback(null, {result: a + b});
        },

        /**
         * Get subtraction result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        subtraction: function (a, b, callback) {
            callback(null, {result: a - b});
        },

        /**
         * Get multiplication result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        multiply: function (a, b, callback) {
            callback(null, {result: a * b});
        },

        /**
         * Get division result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        division: function (a, b, callback) {
            callback(null, {result: a / b});
        }
    };
};

```

## MathController
In controller layer, we would create 4 functions that will invoke arithmetic operations that we wrote on the service layer. First, create a new javascript file named `MathController.js` in the controller directory. This file should contain a function that returns an object containing 4 functions as follows:

- `addition`
- `subtraction`
- `multiply`
- `division`

Each function should have 3 parameters, i.e. `a` (first integer), `b` (second integer) and `callback` (callback function). Before we start writing those functions, we must first declare the service object from the service file that we wrote earlier. The arithmetic controller function should invoke callback function with null as the first parameter and an object containing result property that represents the appropriate arithmetic operation result. Note that in the `division` controller function, we have to make sure that the denominator number should not equal to zero. The final code of the controller file should look like this:

```javascript
'use strict';

module.exports = function (TOOLS, MODULES, CONTANTS) {
    const MathService = TOOLS.SERVICES['MathService'];

    return {
        /**
         * Get addition result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        addition: function (a, b, callback) {
            MathService.addition(a, b, callback);
        },

        /**
         * Get subtraction result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        subtraction: function (a, b, callback) {
            MathService.subtraction(a, b, callback);
        },

        /**
         * Get multiplication result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        multiply: function (a, b, callback) {
            MathService.multiply(a, b, callback);
        },

        /**
         * Get division result of two integers
         * @param a {Number} First integer
         * @param b {Number} Second integer
         * @param callback {Function} Callback function
         */
        division: function (a, b, callback) {
            if (b !== 0) {
                MathService.division(a, b, callback);
            } else {
                let denominatorError = new Error('Denominator (b) cannot be zero!');
                denominatorError.code = 400;
                callback(denominatorError, null);
            }
        }
    };
};

```

## MathInterface
In the interface layer, we would write the interface functions for transforming data from the express framework and pass the data to the controller layer. Each function would have 4 parameters derived from express settings in the system directory. We would place the two integers in the URL's query. The final code of the controller file should look like this:

```javascript
'use strict';

module.exports = function (TOOLS, MODULES, CONTANTS) {
    const MathController = TOOLS.CONTROLLERS['MathController'];

    return {
        /**
         * Get addition result of two integers
         * @param previousData {Object} Data from previous handler
         * @param req {Object} Request object (express)
         * @param res {Object} Response object (express)
         * @param next {Function} Callback function for next handler
         */
        addition: function (previousData, req, res, next) {
            let a = req.query.a;
            let b = req.query.b;
            MathController.addition(a, b, next);
        },

        /**
         * Get subtraction result of two integers
         * @param previousData {Object} Data from previous handler
         * @param req {Object} Request object (express)
         * @param res {Object} Response object (express)
         * @param next {Function} Callback function for next handler
         */
        subtraction: function (previousData, req, res, next) {
            let a = req.query.a;
            let b = req.query.b;
            MathController.subtraction(a, b, next);
        },

        /**
         * Get multiplication result of two integers
         * @param previousData {Object} Data from previous handler
         * @param req {Object} Request object (express)
         * @param res {Object} Response object (express)
         * @param next {Function} Callback function for next handler
         */
        multiply: function (previousData, req, res, next) {
            let a = req.query.a;
            let b = req.query.b;
            MathController.multiply(a, b, next);
        },

        /**
         * Get division result of two integers
         * @param previousData {Object} Data from previous handler
         * @param req {Object} Request object (express)
         * @param res {Object} Response object (express)
         * @param next {Function} Callback function for next handler
         */
        division: function (previousData, req, res, next) {
            let a = req.query.a;
            let b = req.query.b;
            if (b !== 0) {
                MathController.division(a, b, next);
            } else {
                let denominatorError = new Error('Denominator (b) cannot be zero!');
                denominatorError.code = 400;
                next(denominatorError, null);
            }
        }
    };
};

```

## Routing configuration
The final step of developing the core application is configuring the express routes. We would specify the configuration in a new routing file named `math.js` in the routers directory. In this file, we have to specify the endpoint for each function that we have developed, the HTTP method for the endpoint, and the interface handler for each endpoint. The final configuration code should look like this:

```javascript
'use strict';

module.exports = [
    {
        method: 'get',
        endpoint: '/add',
        fileField: null,
        fileObjArray: 'none',
        handlers: [
            'MathInterface.addition'
        ]
    },
    {
        method: 'get',
        endpoint: '/subtract',
        fileField: null,
        fileObjArray: 'none',
        handlers: [
            'MathInterface.subtraction'
        ]
    },
    {
        method: 'get',
        endpoint: '/multiply',
        fileField: null,
        fileObjArray: 'none',
        handlers: [
            'MathInterface.multiply'
        ]
    },
    {
        method: 'get',
        endpoint: '/divide',
        fileField: null,
        fileObjArray: 'none',
        handlers: [
            'MathInterface.division'
        ]
    }
];

```

## Write tests
After we develop the main application, we would now write the automation tests code. The automation tests consist of 3 different type, i.e. connection, unit-test, and web-test. The tests files we would write will cover unit-test and web-test only. Each test function should cover all corner cases.

### Service test
Create `math.js` file in the `src/tests/unit-test/services` directory. The test file should look like this:

```javascript
const chai = require('chai');
let mathService;
let should = chai.should();

describe('Service: MathService', function () {
    before('load helpers', function (done) {
        mathService = global.services['MathService'];
        done();
    });

    describe('#addition()', function () {
        it('should return addition result', function (done) {
            mathService.addition(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(2);
                done();
            });
        });
    });

    describe('#subtraction()', function () {
        it('should return subtraction result', function (done) {
            mathService.subtraction(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(0);
                done();
            });
        });
    });

    describe('#multiply()', function () {
        it('should return multiplication result', function (done) {
            mathService.multiply(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(1);
                done();
            });
        });
    });

    describe('#division()', function () {
        it('should return division result', function (done) {
            mathService.division(6, 2, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(3);
                done();
            });
        });
    });
});

```

### Controller test
Create `math.js` file in the `src/tests/unit-test/controllers` directory. The test file should look like this:

```javascript
const chai = require('chai');
let mathController;
let should = chai.should();

describe('Service: MathController', function () {
    before('load helpers', function (done) {
        mathController = global.controllers['MathController'];
        done();
    });

    describe('#addition()', function () {
        it('should return addition result', function (done) {
            mathController.addition(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(2);
                done();
            });
        });
    });

    describe('#subtraction()', function () {
        it('should return subtraction result', function (done) {
            mathController.subtraction(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(0);
                done();
            });
        });
    });

    describe('#multiply()', function () {
        it('should return multiplication result', function (done) {
            mathController.multiply(1, 1, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(1);
                done();
            });
        });
    });

    describe('#division()', function () {
        it('should return division result', function (done) {
            mathController.division(6, 2, function (err, result) {
                should.not.exist(err);
                should.exist(result);
                result.should.be.an('object');
                result.result.should.be.a('number');
                result.result.should.equal(3);
                done();
            });
        });
    });

    describe('#division()', function () {
        it('should return division error', function (done) {
            mathController.division(6, 0, function (err, result) {
                should.not.exist(result);
                should.exist(err);
                err.should.be.an('error');
                err.code.should.equal(400);
                done();
            });
        });
    });
});

```

### API test
Create `math.js` file in the `src/tests/web-test` directory. The test file should look like this:

```javascript
/**
 * Created by rakhmatullahyoga on 22/09/17.
 */

const chai = require('chai');
const chaiHttp = require('chai-http');
const should = chai.should();
chai.use(chaiHttp);

describe('Express endpoints', function () {
    describe('GET /math/add', function () {
        it('should return success response', function (done) {
            chai.request(global.express_server).get('/math/add').query({a: 1, b: 1}).end(function (err, response) {
                if (err) {
                    done(err);
                } else {
                    response.should.have.status(200);
                    response.should.be.an('object');
                    done();
                }
            });
        });
    });

    describe('GET /math/subtract', function () {
        it('should return success response', function (done) {
            chai.request(global.express_server).get('/math/subtract').query({a: 1, b: 1}).end(function (err, response) {
                if (err) {
                    done(err);
                } else {
                    response.should.have.status(200);
                    response.should.be.an('object');
                    done();
                }
            });
        });
    });

    describe('GET /math/multiply', function () {
        it('should return success response', function (done) {
            chai.request(global.express_server).get('/math/multiply').query({a: 1, b: 2}).end(function (err, response) {
                if (err) {
                    done(err);
                } else {
                    response.should.have.status(200);
                    response.should.be.an('object');
                    done();
                }
            });
        });
    });

    describe('GET /math/divide', function () {
        it('should return success response', function (done) {
            chai.request(global.express_server).get('/math/divide').query({a: 6, b: 2}).end(function (err, response) {
                if (err) {
                    done(err);
                } else {
                    response.should.have.status(200);
                    response.should.be.an('object');
                    done();
                }
            });
        });
    });

    describe('GET /math/divide', function () {
        it('should return failure response', function (done) {
            chai.request(global.express_server).get('/math/divide').query({a: 1, b: 0}).end(function (err, response) {
                if (err) {
                    should.exist(err);
                }
                should.exist(response);
                err.status.should.equal(400);
                response.statusCode.should.equal(400);
                done();
            });
        });
    });
});

```

## Running tests
You could run the tests files we have developed earlier by using 2 approaches, i.e. running `npm test` at the root directory, or by running the `test.sh` script file in `build` directory. The test environment includes the code coverage inspection. The result of the test would appear like this:

```
  Database connectivity
    Sequelize ORM
sequelize deprecated String based operators are now deprecated. Please use Symbol based operators for better security, read more at http://docs.sequelizejs.com/manual/tutorial/querying.html#operators node_modules/sequelize/lib/sequelize.js:242:13
      ✓ should connect to sequelize and database server (315ms)
    Mongoose schema
      ✓ should connect to mongoose and mongodb server
    Redis in-memory data
      ✓ should connect to redis server

  Initiate application
    ✓ Setup controllers, services and express server as global variables (545ms)

  Service: MathController
    #addition()
      ✓ should return addition result
    #subtraction()
      ✓ should return subtraction result
    #multiply()
      ✓ should return multiplication result
    #division()
      ✓ should return division result
    #division()
      ✓ should return division error

  Controller: WelcomeController
    #welcome()
      ✓ should return a welcome message

  Service: MathService
    #addition()
      ✓ should return addition result
    #subtraction()
      ✓ should return subtraction result
    #multiply()
      ✓ should return multiplication result
    #division()
      ✓ should return division result

  Service: WelcomeService
    #welcome()
      ✓ should return a welcome message

  Express endpoints
    GET /
info:  date=2018-02-14T11:02:22.542Z, method=GET, url=/, type=reqlog, status=200, response_time=9
      ✓ should return success response (42ms)
    POST /
info:  date=2018-02-14T11:02:22.573Z, method=POST, url=/, type=reqlog, status=404, response_time=1
      ✓ should return failure response

  Express endpoints
    GET /math/add
info:  date=2018-02-14T11:02:22.582Z, method=GET, url=/math/add?a=1&b=1, type=reqlog, status=200, response_time=1
      ✓ should return success response
    GET /math/subtract
info:  date=2018-02-14T11:02:22.588Z, method=GET, url=/math/subtract?a=1&b=1, type=reqlog, status=200, response_time=0
      ✓ should return success response
    GET /math/multiply
info:  date=2018-02-14T11:02:22.592Z, method=GET, url=/math/multiply?a=1&b=2, type=reqlog, status=200, response_time=1
      ✓ should return success response
    GET /math/divide
info:  date=2018-02-14T11:02:22.598Z, method=GET, url=/math/divide?a=6&b=2, type=reqlog, status=200, response_time=0
      ✓ should return success response
    GET /math/divide
info:  date=2018-02-14T11:02:22.603Z, method=GET, url=/math/divide?a=1&b=0, type=reqlog, status=400, response_time=1
      ✓ should return failure response

  Close express server
    ✓ Close express server


  23 passing (1s)

=============================================================================
Writing coverage object [/mnt/3E2C33AA2C335BD9/Ngoding/Exploration/WebProject/WebService/Node-Service/coverage/coverage.json]
Writing coverage reports at [/mnt/3E2C33AA2C335BD9/Ngoding/Exploration/WebProject/WebService/Node-Service/coverage]
=============================================================================

=============================== Coverage summary ===============================
Statements   : 91.35% ( 190/208 )
Branches     : 63.75% ( 51/80 )
Functions    : 91.53% ( 54/59 )
Lines        : 91.35% ( 190/208 )
================================================================================

```

## Conclusions
By following this tutorial, we could develop a simple REST API application that includes the core application itself and the comprehensive test for the application. We could run the application using this framework by using Node.js native engine or Docker engine. The entire tutorial codes could be viewed on [tutorial](https://github.com/rakhmatullahyoga/express-start/tree/tutorial) branch of the repository.