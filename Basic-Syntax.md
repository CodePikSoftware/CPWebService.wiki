The CPWebSerice will use following basic syntax to send any HTTP GET, POST Request to a web address.

`CPWebService login = new CPWebService("http://www.url.com/api/page.php", new codepik.CPWebServiceResponse() {`

        `@Override`
        `public void getAPIResponse(CPResponse output) {`
        `//Executed when the response is recieved`
            `System.out.println(output.getResponseCode()); //Prints the Response code`
            `System.out.println(output.getResponseText()); //Prints the Response Body`


        `}`
    `});`

`//Optional : add parameters to the request body      `
`login.addParameter("parameter1","value");`
`login.addParameter("parameter2","value");`

`//send the request to the server URL provided`
`login.run();`
