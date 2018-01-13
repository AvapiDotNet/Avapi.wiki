## What TIME_SERIES_MONTHLY_ADJUSTED does?
This API returns monthly adjusted time series (last trading day of each month, monthly open, monthly high, monthly low, monthly close, monthly adjusted close, monthly volume, monthly dividend) of the equity specified, covering up to 20 years of historical data. The latest data point is the cumulative prices and volume information for the month (or partial month) that contains the current trading day, updated realtime. The related REST API documentation is [here](https://www.alphavantage.co/documentation/#monthlyadj)  

***
## Including the TIME_SERIES_MONTHLY_ADJUSTED namespace
The very first thing to do before diving into TIME_SERIES_MONTHLY_ADJUSTED calls is to include the right namespace.  

```

using Avapi.AvapiTIME_SERIES_MONTHLY_ADJUSTED

```

## How to get a TIME_SERIES_MONTHLY_ADJUSTED object?
The TIME_SERIES_MONTHLY_ADJUSTED object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the TIME_SERIES_MONTHLY_ADJUSTED from it.
```

...
Int_TIME_SERIES_MONTHLY_ADJUSTED timeseriesmonthlyadjusted = 
	connection.GetQueryObject_TIME_SERIES_MONTHLY_ADJUSTED();

```

## Perform a TIME_SERIES_MONTHLY_ADJUSTED Synchronous Request
To perform a TIME_SERIES_MONTHLY_ADJUSTED request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED Query(string symbol,
		TIME_SERIES_MONTHLY_ADJUSTED_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED QueryPrimitive(string symbol,
		string datatype [OPTIONAL]);

```  

## Perform an TIME_SERIES_MONTHLY_ADJUSTED Asynchronous Request
To perform an TIME_SERIES_MONTHLY_ADJUSTED asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED> QueryAsync(string symbol,
		TIME_SERIES_MONTHLY_ADJUSTED_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED> QueryAsync(string symbol,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the TIME_SERIES_MONTHLY_ADJUSTED request.  
* **symbol**: The name of the equity
* **datatype [OPTIONAL]**: It is a optional value; json and csv are accepted with the following specifications: json returns the monthly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **TIME_SERIES_MONTHLY_ADJUSTED_datatype**

**TIME_SERIES_MONTHLY_ADJUSTED_datatype**: It is a optional value; json and csv are accepted with the following specifications: json returns the monthly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.
```  

public enum TIME_SERIES_MONTHLY_ADJUSTED_datatype
{
	none,
	json,
	csv
}

```  
  

***
## TIME_SERIES_MONTHLY_ADJUSTED Response
The response of a TIME_SERIES_MONTHLY_ADJUSTED request is an object that implements the **IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED** interface.
```

public interface IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED
{
    string RawData
    {
        get;
    }
    IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED_Content**.
  

***
## Complete Example of a Console App: Display the result of a TIME_SERIES_MONTHLY_ADJUSTED request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiTIME_SERIES_MONTHLY_ADJUSTED;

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

            // Get the TIME_SERIES_MONTHLY_ADJUSTED query object
            Int_TIME_SERIES_MONTHLY_ADJUSTED time_series_monthly_adjusted =
                connection.GetQueryObject_TIME_SERIES_MONTHLY_ADJUSTED();

            // Perform the TIME_SERIES_MONTHLY_ADJUSTED request and get the result
            IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED time_series_monthly_adjustedResponse = 
            time_series_monthly_adjusted.Query(
                 "MSFT",
                 Const_TIME_SERIES_MONTHLY_ADJUSTED.TIME_SERIES_MONTHLY_ADJUSTED_datatype.json);

            // Printout the results
            Console.WriteLine("******** RAW DATA TIME_SERIES_MONTHLY_ADJUSTED ********");
            Console.WriteLine(time_series_monthly_adjustedResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA TIME_SERIES_MONTHLY_ADJUSTED ********");
            var data = time_series_monthly_adjustedResponse.Data;
            if (data.Error)
            {
                Console.WriteLine(data.ErrorMessage);
            }
            else
            {
                Console.WriteLine("Information: " + data.MetaData.Information);
                Console.WriteLine("Symbol: " + data.MetaData.Symbol);
                Console.WriteLine("LastRefreshed: " + data.MetaData.LastRefreshed);
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var timeseries in data.TimeSeries)
                {
                    Console.WriteLine("open: " + timeseries.open);
                    Console.WriteLine("high: " + timeseries.high);
                    Console.WriteLine("low: " + timeseries.low);
                    Console.WriteLine("close: " + timeseries.close);
                    Console.WriteLine("adjustedclose: " + timeseries.adjustedclose);
                    Console.WriteLine("volume: " + timeseries.volume);
                    Console.WriteLine("dividendamount: " + timeseries.dividendamount);
                    Console.WriteLine("DateTime: " + timeseries.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a TIME_SERIES_MONTHLY_ADJUSTED request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiTIME_SERIES_MONTHLY_ADJUSTED
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_TIME_SERIES_MONTHLY_ADJUSTED m_time_series_monthly_adjusted;
        private IAvapiResponse_TIME_SERIES_MONTHLY_ADJUSTED m_time_series_monthly_adjustedResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the TIME_SERIES_MONTHLY_ADJUSTED query object
            m_time_series_monthly_adjusted = m_connection.GetQueryObject_TIME_SERIES_MONTHLY_ADJUSTED();

            base.OnLoad(e);
        }

        private async void TIME_SERIES_MONTHLY_ADJUSTEDAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the TIME_SERIES_MONTHLY_ADJUSTED request and get the result
            m_time_series_monthly_adjustedResponse = 
                await m_time_series_monthly_adjusted.QueryAsync(
                     "MSFT",
                     Const_TIME_SERIES_MONTHLY_ADJUSTED.TIME_SERIES_MONTHLY_ADJUSTED_datatype.json);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA TIME_SERIES_MONTHLY_ADJUSTED ********" + "\n");
            resultTextBox.AppendText(m_time_series_monthly_adjustedResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA TIME_SERIES_MONTHLY_ADJUSTED ********" + "\n");
            var data = m_time_series_monthly_adjustedResponse.Data;
            if (data.Error)
            {
                resultTextBox.AppendText(data.ErrorMessage + "\n");
            }
            else
            {
                resultTextBox.AppendText("Information: " + data.MetaData.Information + "\n");
                resultTextBox.AppendText("Symbol: " + data.MetaData.Symbol + "\n");
                resultTextBox.AppendText("LastRefreshed: " + data.MetaData.LastRefreshed + "\n");
                resultTextBox.AppendText("TimeZone: " + data.MetaData.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
                resultTextBox.AppendText("========================" + "\n");
                foreach (var timeseries in data.TimeSeries)
                {
                    resultTextBox.AppendText("open: " + timeseries.open + "\n");
                    resultTextBox.AppendText("high: " + timeseries.high + "\n");
                    resultTextBox.AppendText("low: " + timeseries.low + "\n");
                    resultTextBox.AppendText("close: " + timeseries.close + "\n");
                    resultTextBox.AppendText("adjustedclose: " + timeseries.adjustedclose + "\n");
                    resultTextBox.AppendText("volume: " + timeseries.volume + "\n");
                    resultTextBox.AppendText("dividendamount: " + timeseries.dividendamount + "\n");
                    resultTextBox.AppendText("DateTime: " + timeseries.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
