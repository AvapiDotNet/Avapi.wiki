## What TIME_SERIES_WEEKLY does?
This API returns weekly time series (last trading day of each week, weekly open, weekly high, weekly low, weekly close, weekly volume) of the equity specified, covering up to 20 years of historical data. The latest data point is the week that contains the current trading day (updated realtime). The related REST API documentation is [here](https://www.alphavantage.co/documentation/#weekly)  

***
## Including the TIME_SERIES_WEEKLY namespace
The very first thing to do before diving into TIME_SERIES_WEEKLY calls is to include the right namespace.  

```

using Avapi.AvapiTIME_SERIES_WEEKLY

```

## How to get a TIME_SERIES_WEEKLY object?
The TIME_SERIES_WEEKLY object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the TIME_SERIES_WEEKLY from it.
```

...
Int_TIME_SERIES_WEEKLY timeseriesweekly = 
	connection.GetQueryObject_TIME_SERIES_WEEKLY();

```

## Perform a TIME_SERIES_WEEKLY Synchronous Request
To perform a TIME_SERIES_WEEKLY request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_TIME_SERIES_WEEKLY Query(string symbol,
		TIME_SERIES_WEEKLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_TIME_SERIES_WEEKLY QueryPrimitive(string symbol,
		string datatype [OPTIONAL]);

```  

## Perform an TIME_SERIES_WEEKLY Asynchronous Request
To perform an TIME_SERIES_WEEKLY asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_TIME_SERIES_WEEKLY> QueryAsync(string symbol,
		TIME_SERIES_WEEKLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_TIME_SERIES_WEEKLY> QueryAsync(string symbol,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the TIME_SERIES_WEEKLY request.  
* **symbol**: The name of the equity
* **datatype [OPTIONAL]**: It is a optional value; json and csv are accepted with the following specifications: json returns the weekly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **TIME_SERIES_WEEKLY_datatype**

**TIME_SERIES_WEEKLY_datatype**: It is a optional value; json and csv are accepted with the following specifications: json returns the weekly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.
```  

public enum TIME_SERIES_WEEKLY_datatype
{
	none,
	json,
	csv
}

```  
  

***
## TIME_SERIES_WEEKLY Response
The response of a TIME_SERIES_WEEKLY request is an object that implements the **IAvapiResponse_TIME_SERIES_WEEKLY** interface.
```

public interface IAvapiResponse_TIME_SERIES_WEEKLY
{
    string RawData
    {
        get;
    }
    IAvapiResponse_TIME_SERIES_WEEKLY_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_TIME_SERIES_WEEKLY** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_TIME_SERIES_WEEKLY_Content**.
  

***
## Complete Example of a Console App: Display the result of a TIME_SERIES_WEEKLY request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiTIME_SERIES_WEEKLY;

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

            // Get the TIME_SERIES_WEEKLY query object
            Int_TIME_SERIES_WEEKLY time_series_weekly =
                connection.GetQueryObject_TIME_SERIES_WEEKLY();

            // Perform the TIME_SERIES_WEEKLY request and get the result
            IAvapiResponse_TIME_SERIES_WEEKLY time_series_weeklyResponse = 
            time_series_weekly.Query(
                 "MSFT",
                 Const_TIME_SERIES_WEEKLY.TIME_SERIES_WEEKLY_datatype.json);

            // Printout the results
            Console.WriteLine("******** RAW DATA TIME_SERIES_WEEKLY ********");
            Console.WriteLine(time_series_weeklyResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA TIME_SERIES_WEEKLY ********");
            var data = time_series_weeklyResponse.Data;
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
                    Console.WriteLine("volume: " + timeseries.volume);
                    Console.WriteLine("DateTime: " + timeseries.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a TIME_SERIES_WEEKLY request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiTIME_SERIES_WEEKLY
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_TIME_SERIES_WEEKLY m_time_series_weekly;
        private IAvapiResponse_TIME_SERIES_WEEKLY m_time_series_weeklyResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the TIME_SERIES_WEEKLY query object
            m_time_series_weekly = m_connection.GetQueryObject_TIME_SERIES_WEEKLY();

            base.OnLoad(e);
        }

        private async void TIME_SERIES_WEEKLYAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the TIME_SERIES_WEEKLY request and get the result
            m_time_series_weeklyResponse = 
                await m_time_series_weekly.QueryAsync(
                     "MSFT",
                     Const_TIME_SERIES_WEEKLY.TIME_SERIES_WEEKLY_datatype.json);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA TIME_SERIES_WEEKLY ********" + "\n");
            resultTextBox.AppendText(m_time_series_weeklyResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA TIME_SERIES_WEEKLY ********" + "\n");
            var data = m_time_series_weeklyResponse.Data;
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
                    resultTextBox.AppendText("volume: " + timeseries.volume + "\n");
                    resultTextBox.AppendText("DateTime: " + timeseries.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
