## What CURRENCY_EXCHANGE_RATE does?
This API returns the realtime exchange rate for any pair of digital currency (e.g., Bitcoin) or physical currency (e.g., USD). The related REST API documentation is [here](https://www.alphavantage.co/documentation/#currency-exchange)  

***
## Including the CURRENCY_EXCHANGE_RATE namespace
The very first thing to do before diving into CURRENCY_EXCHANGE_RATE calls is to include the right namespace.  

```

using Avapi.AvapiCURRENCY_EXCHANGE_RATE

```

## How to get a CURRENCY_EXCHANGE_RATE object?
The CURRENCY_EXCHANGE_RATE object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the CURRENCY_EXCHANGE_RATE from it.
```

...
Int_CURRENCY_EXCHANGE_RATE currencyexchangerate = 
	connection.GetQueryObject_CURRENCY_EXCHANGE_RATE();

```

## Perform a CURRENCY_EXCHANGE_RATE Synchronous Request
To perform a CURRENCY_EXCHANGE_RATE request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_CURRENCY_EXCHANGE_RATE Query(string from_currency,
		string to_currency);

```  

2. **The request without constants**:

```

IAvapiResponse_CURRENCY_EXCHANGE_RATE QueryPrimitive(string from_currency,
		string to_currency);

```  

## Perform an CURRENCY_EXCHANGE_RATE Asynchronous Request
To perform an CURRENCY_EXCHANGE_RATE asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_CURRENCY_EXCHANGE_RATE> QueryAsync(string from_currency,
		string to_currency);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_CURRENCY_EXCHANGE_RATE> QueryAsync(string from_currency,
		string to_currency);

```  

### Parameters
The parameters below are needed to perform the CURRENCY_EXCHANGE_RATE request.  
* **from_currency**: The currency you would like to get the exchange rate for. It can either be a physical currency or digital/crypto currency
* **to_currency**: The destination currency for the exchange rate. It can either be a physical currency or digital/crypto currency

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:

  

***
## CURRENCY_EXCHANGE_RATE Response
The response of a CURRENCY_EXCHANGE_RATE request is an object that implements the **IAvapiResponse_CURRENCY_EXCHANGE_RATE** interface.
```

public interface IAvapiResponse_CURRENCY_EXCHANGE_RATE
{
    string RawData
    {
        get;
    }
    IAvapiResponse_CURRENCY_EXCHANGE_RATE_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_CURRENCY_EXCHANGE_RATE** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_CURRENCY_EXCHANGE_RATE_Content**.
  

***
## Complete Example of a Console App: Display the result of a CURRENCY_EXCHANGE_RATE request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiCURRENCY_EXCHANGE_RATE;

namespace Avapi
{
    public class Example
    {
        static void Main()
        {
            // Creating the connection object
            IAvapiConnection connection = AvapiConnection.Instance;

            // Set up the connection and pass the API_KEY provided by alphavantage.co
            connection.Connect("Your Alpha Vantage API Key !!!!");

            // Get the CURRENCY_EXCHANGE_RATE query object
            Int_CURRENCY_EXCHANGE_RATE currency_exchange_rate =
                connection.GetQueryObject_CURRENCY_EXCHANGE_RATE();

            // Perform the CURRENCY_EXCHANGE_RATE request and get the result
            IAvapiResponse_CURRENCY_EXCHANGE_RATE currency_exchange_rateResponse = 
            currency_exchange_rate.Query(
                 null,
                 null);

            // Printout the results
            Console.WriteLine("******** RAW DATA CURRENCY_EXCHANGE_RATE ********");
            Console.WriteLine(currency_exchange_rateResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA CURRENCY_EXCHANGE_RATE ********");
            var data = currency_exchange_rateResponse.Data;
            if (data.Error)
            {
                Console.WriteLine(data.ErrorMessage);
            }
            else
            {
                Console.WriteLine("FromCurrencyCode: " + data.FromCurrencyCode);
                Console.WriteLine("FromCurrencyName: " + data.FromCurrencyName);
                Console.WriteLine("ToCurrencyCode: " + data.ToCurrencyCode);
                Console.WriteLine("ToCurrencyName: " + data.ToCurrencyName);
                Console.WriteLine("ExchangeRate: " + data.ExchangeRate);
                Console.WriteLine("LastRefreshed: " + data.LastRefreshed);
                Console.WriteLine("TimeZone: " + data.TimeZone);
                Console.WriteLine("========================");
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a CURRENCY_EXCHANGE_RATE request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiCURRENCY_EXCHANGE_RATE
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_CURRENCY_EXCHANGE_RATE m_currency_exchange_rate;
        private IAvapiResponse_CURRENCY_EXCHANGE_RATE m_currency_exchange_rateResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the CURRENCY_EXCHANGE_RATE query object
            m_currency_exchange_rate = m_connection.GetQueryObject_CURRENCY_EXCHANGE_RATE();

            base.OnLoad(e);
        }

        private async void CURRENCY_EXCHANGE_RATEAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the CURRENCY_EXCHANGE_RATE request and get the result
            m_currency_exchange_rateResponse = 
                await m_currency_exchange_rate.QueryAsync(
                     null,
                     null);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA CURRENCY_EXCHANGE_RATE ********" + "\n");
            resultTextBox.AppendText(m_currency_exchange_rateResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA CURRENCY_EXCHANGE_RATE ********" + "\n");
            var data = m_currency_exchange_rateResponse.Data;
            if (data.Error)
            {
                resultTextBox.AppendText(data.ErrorMessage + "\n");
            }
            else
            {
                resultTextBox.AppendText("FromCurrencyCode: " + data.FromCurrencyCode + "\n");
                resultTextBox.AppendText("FromCurrencyName: " + data.FromCurrencyName + "\n");
                resultTextBox.AppendText("ToCurrencyCode: " + data.ToCurrencyCode + "\n");
                resultTextBox.AppendText("ToCurrencyName: " + data.ToCurrencyName + "\n");
                resultTextBox.AppendText("ExchangeRate: " + data.ExchangeRate + "\n");
                resultTextBox.AppendText("LastRefreshed: " + data.LastRefreshed + "\n");
                resultTextBox.AppendText("TimeZone: " + data.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
            }
        }
    }
}

```
