// Request to Runbook =>

const url = `<webhook url>`;

const body: string = JSON.stringify({
   "siteURL": "<url parameter>",

   "pageTitle": "<parameter 2>",

   "targetLanguage": "<parameter 3>"

});

const requestHeaders: Headers = new Headers();

requestHeaders.append('Content-type', 'application/json');

const httpClientOptions: IHttpClientOptions = {

    headers: requestHeaders,

    body: body,

    mode: "no-cors"
};

this.props.context.httpClient.post(url, HttpClient.configurations.v1, httpClientOptions).then(response => {

  console.log(response);

}).catch((error) => { console.log(error);})

// <= Request to Runbook