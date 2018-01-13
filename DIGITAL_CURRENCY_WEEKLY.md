## What DIGITAL_CURRENCY_WEEKLY does?
This API returns the weekly historical time series for a digital currency (e.g., BTC) traded on a specific market (e.g., CNY/Chinese Yuan), refreshed daily at midnight (UTC). Prices and volumes are quoted in both the market-specific currency and USD.
The related REST API documentation is [here](https://www.alphavantage.co/documentation/#currency-weekly)  

***
## Including the DIGITAL_CURRENCY_WEEKLY namespace
The very first thing to do before diving into DIGITAL_CURRENCY_WEEKLY calls is to include the right namespace.  

```

using Avapi.AvapiDIGITAL_CURRENCY_WEEKLY

```

## How to get a DIGITAL_CURRENCY_WEEKLY object?
The DIGITAL_CURRENCY_WEEKLY object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the DIGITAL_CURRENCY_WEEKLY from it.
```

...
Int_DIGITAL_CURRENCY_WEEKLY digitalcurrencyweekly = 
	connection.GetQueryObject_DIGITAL_CURRENCY_WEEKLY();

```

## Perform a DIGITAL_CURRENCY_WEEKLY Synchronous Request
To perform a DIGITAL_CURRENCY_WEEKLY request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_WEEKLY Query(string symbol,
		string market,
		DIGITAL_CURRENCY_WEEKLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_WEEKLY QueryPrimitive(string symbol,
		string market,
		string datatype [OPTIONAL]);

```  

## Perform an DIGITAL_CURRENCY_WEEKLY Asynchronous Request
To perform an DIGITAL_CURRENCY_WEEKLY asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_DIGITAL_CURRENCY_WEEKLY> QueryAsync(string symbol,
		string market,
		DIGITAL_CURRENCY_WEEKLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_DIGITAL_CURRENCY_WEEKLY> QueryAsync(string symbol,
		string market,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the DIGITAL_CURRENCY_WEEKLY request.  
* **symbol**: The digital/crypto currency of your choice
* **market**: The exchange market of your choice
* **datatype [OPTIONAL]**: It is a optional value; json and csv are accepted with the following specifications: json returns the weekly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **DIGITAL_CURRENCY_WEEKLY_datatype**

**DIGITAL_CURRENCY_WEEKLY_datatype**: It is a optional value; json and csv are accepted with the following specifications: json returns the weekly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.
```  

public enum DIGITAL_CURRENCY_WEEKLY_datatype
{
	none,
	json,
	csv
}

```  
  

***
## DIGITAL_CURRENCY_WEEKLY Response
The response of a DIGITAL_CURRENCY_WEEKLY request is an object that implements the **IAvapiResponse_DIGITAL_CURRENCY_WEEKLY** interface.
```

public interface IAvapiResponse_DIGITAL_CURRENCY_WEEKLY
{
    string RawData
    {
        get;
    }
    IAvapiResponse_DIGITAL_CURRENCY_WEEKLY_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_DIGITAL_CURRENCY_WEEKLY** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_DIGITAL_CURRENCY_WEEKLY_Content**.
  

***
## Complete Example of a Console App: Display the result of a DIGITAL_CURRENCY_WEEKLY request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiDIGITAL_CURRENCY_WEEKLY;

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

            // Get the DIGITAL_CURRENCY_WEEKLY query object
            Int_DIGITAL_CURRENCY_WEEKLY digital_currency_weekly =
                connection.GetQueryObject_DIGITAL_CURRENCY_WEEKLY();

            // Perform the DIGITAL_CURRENCY_WEEKLY request and get the result
            IAvapiResponse_DIGITAL_CURRENCY_WEEKLY digital_currency_weeklyResponse = 
            digital_currency_weekly.Query(
                 "MSFT",
                 null,
                 Const_DIGITAL_CURRENCY_WEEKLY.DIGITAL_CURRENCY_WEEKLY_datatype.json);

            // Printout the results
            Console.WriteLine("******** RAW DATA DIGITAL_CURRENCY_WEEKLY ********");
            Console.WriteLine(digital_currency_weeklyResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA DIGITAL_CURRENCY_WEEKLY ********");
            var data = digital_currency_weeklyResponse.Data;
            if (data.Error)
            {
                Console.WriteLine(data.ErrorMessage);
            }
            else
            {
                Console.WriteLine("Information: " + data.MetaData.Information);
                Console.WriteLine("DigitalCurrencyCode: " + data.MetaData.DigitalCurrencyCode);
                Console.WriteLine("DigitalCurrencyName: " + data.MetaData.DigitalCurrencyName);
                Console.WriteLine("MarketCode: " + data.MetaData.MarketCode);
                Console.WriteLine("MarketName: " + data.MetaData.MarketName);
                Console.WriteLine("LastRefreshed: " + data.MetaData.LastRefreshed);
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var timeseries in data.TimeSeries)
                {
                    Console.WriteLine("Open: " + timeseries.Open);
                    Console.WriteLine("OpenUSD: " + timeseries.OpenUSD);
                    Console.WriteLine("High: " + timeseries.High);
                    Console.WriteLine("HighUSD: " + timeseries.HighUSD);
                    Console.WriteLine("Low: " + timeseries.Low);
                    Console.WriteLine("LowUSD: " + timeseries.LowUSD);
                    Console.WriteLine("Close: " + timeseries.Close);
                    Console.WriteLine("CloseUSD: " + timeseries.CloseUSD);
                    Console.WriteLine("Volume: " + timeseries.Volume);
                    Console.WriteLine("MarketCapUSD: " + timeseries.MarketCapUSD);
                    Console.WriteLine("DateTime: " + timeseries.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a DIGITAL_CURRENCY_WEEKLY request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiDIGITAL_CURRENCY_WEEKLY
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_DIGITAL_CURRENCY_WEEKLY m_digital_currency_weekly;
        private IAvapiResponse_DIGITAL_CURRENCY_WEEKLY m_digital_currency_weeklyResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the DIGITAL_CURRENCY_WEEKLY query object
            m_digital_currency_weekly = m_connection.GetQueryObject_DIGITAL_CURRENCY_WEEKLY();

            base.OnLoad(e);
        }

        private async void DIGITAL_CURRENCY_WEEKLYAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the DIGITAL_CURRENCY_WEEKLY request and get the result
            m_digital_currency_weeklyResponse = 
                await m_digital_currency_weekly.QueryAsync(
                     "MSFT",
                     null,
                     Const_DIGITAL_CURRENCY_WEEKLY.DIGITAL_CURRENCY_WEEKLY_datatype.json);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA DIGITAL_CURRENCY_WEEKLY ********" + "\n");
            resultTextBox.AppendText(m_digital_currency_weeklyResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA DIGITAL_CURRENCY_WEEKLY ********" + "\n");
            var data = m_digital_currency_weeklyResponse.Data;
            if (data.Error)
            {
                resultTextBox.AppendText(data.ErrorMessage + "\n");
            }
            else
            {
                resultTextBox.AppendText("Information: " + data.MetaData.Information + "\n");
                resultTextBox.AppendText("DigitalCurrencyCode: " + data.MetaData.DigitalCurrencyCode + "\n");
                resultTextBox.AppendText("DigitalCurrencyName: " + data.MetaData.DigitalCurrencyName + "\n");
                resultTextBox.AppendText("MarketCode: " + data.MetaData.MarketCode + "\n");
                resultTextBox.AppendText("MarketName: " + data.MetaData.MarketName + "\n");
                resultTextBox.AppendText("LastRefreshed: " + data.MetaData.LastRefreshed + "\n");
                resultTextBox.AppendText("TimeZone: " + data.MetaData.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
                resultTextBox.AppendText("========================" + "\n");
                foreach (var timeseries in data.TimeSeries)
                {
                    resultTextBox.AppendText("Open: " + timeseries.Open + "\n");
                    resultTextBox.AppendText("OpenUSD: " + timeseries.OpenUSD + "\n");
                    resultTextBox.AppendText("High: " + timeseries.High + "\n");
                    resultTextBox.AppendText("HighUSD: " + timeseries.HighUSD + "\n");
                    resultTextBox.AppendText("Low: " + timeseries.Low + "\n");
                    resultTextBox.AppendText("LowUSD: " + timeseries.LowUSD + "\n");
                    resultTextBox.AppendText("Close: " + timeseries.Close + "\n");
                    resultTextBox.AppendText("CloseUSD: " + timeseries.CloseUSD + "\n");
                    resultTextBox.AppendText("Volume: " + timeseries.Volume + "\n");
                    resultTextBox.AppendText("MarketCapUSD: " + timeseries.MarketCapUSD + "\n");
                    resultTextBox.AppendText("DateTime: " + timeseries.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
