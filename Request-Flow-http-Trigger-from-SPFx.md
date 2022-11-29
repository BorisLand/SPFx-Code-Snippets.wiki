// Request to Flow http trigger =>

const xhr: XMLHttpRequest = new XMLHttpRequest();          

const body: string = JSON.stringify({

    "siteURL": "<url>",
    "pageTitle": "<parameter 2>",
    "targetLanguage": "<parameter 3>"
});

xhr.open('POST', "<url Flow Trigger>", true);

xhr.setRequestHeader("Content-Type", "application/json;charset=UTF-8");

xhr.responseType = 'json';

xhr.onload = () => {

    const status: number = xhr.status;

    if (status === 200) {

        console.log(xhr.response);

    }

};

xhr.send(body)

// <= Request to Flow http trigger