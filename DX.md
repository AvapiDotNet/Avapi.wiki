## What DX does?
This API returns the directional movement index (DX) values. The related REST API documentation is [here](https://www.alphavantage.co/documentation/#dx)  

***
## Including the DX namespace
The very first thing to do before diving into DX calls is to include the right namespace.  

```

using Avapi.AvapiDX

```

## How to get a DX object?
The DX object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the DX from it.
```

...
Int_DX dx = 
	connection.GetQueryObject_DX();

```

## Perform a DX Synchronous Request
To perform a DX request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_DX Query(string symbol,
		DX_interval interval,
		int time_period);

```  

2. **The request without constants**:

```

IAvapiResponse_DX QueryPrimitive(string symbol,
		string interval,
		string time_period);

```  

## Perform an DX Asynchronous Request
To perform an DX asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_DX> QueryAsync(string symbol,
		DX_interval interval,
		int time_period);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_DX> QueryAsync(string symbol,
		string interval,
		string time_period);

```  

### Parameters
The parameters below are needed to perform the DX request.  
* **symbol**: The name of the equity
* **interval**: The time interval between two consecutive data points in the time series.
* **time_period**: Number of data points used to calculate each DX value. 

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **DX_interval**

**DX_interval**: The time interval between two consecutive data points in the time series.
```  

public enum DX_interval
{
	none,
	n_1min,
	n_5min,
	n_15min,
	n_30min,
	n_60min,
	daily,
	weekly,
	monthly
}

```  
  

***
## DX Response
The response of a DX request is an object that implements the **IAvapiResponse_DX** interface.
```

public interface IAvapiResponse_DX
{
    string RawData
    {
        get;
    }
    IAvapiResponse_DX_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_DX** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_DX_Content**.
  

***
## Complete Example of a Console App: Display the result of a DX request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiDX;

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

            // Get the DX query object
            Int_DX dx =
                connection.GetQueryObject_DX();

            // Perform the DX request and get the result
            IAvapiResponse_DX dxResponse = 
            dx.Query(
                 "MSFT",
                 Const_DX.DX_interval.n_1min,
                 10);

            // Printout the results
            Console.WriteLine("******** RAW DATA DX ********");
            Console.WriteLine(dxResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA DX ********");
            var data = dxResponse.Data;
            if (data.Error)
            {
                Console.WriteLine(data.ErrorMessage);
            }
            else
            {
                Console.WriteLine("Symbol: " + data.MetaData.Symbol);
                Console.WriteLine("Indicator: " + data.MetaData.Indicator);
                Console.WriteLine("LastRefreshed: " + data.MetaData.LastRefreshed);
                Console.WriteLine("Interval: " + data.MetaData.Interval);
                Console.WriteLine("TimePeriod: " + data.MetaData.TimePeriod);
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var technical in data.TechnicalIndicator)
                {
                    Console.WriteLine("DX: " + technical.DX);
                    Console.WriteLine("DateTime: " + technical.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a DX request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiDX
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_DX m_dx;
        private IAvapiResponse_DX m_dxResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the DX query object
            m_dx = m_connection.GetQueryObject_DX();

            base.OnLoad(e);
        }

        private async void DXAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the DX request and get the result
            m_dxResponse = 
                await m_dx.QueryAsync(
                     "MSFT",
                     Const_DX.DX_interval.n_1min,
                     10);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA DX ********" + "\n");
            resultTextBox.AppendText(m_dxResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA DX ********" + "\n");
            var data = m_dxResponse.Data;
            if (data.Error)
            {
                resultTextBox.AppendText(data.ErrorMessage + "\n");
            }
            else
            {
                resultTextBox.AppendText("Symbol: " + data.MetaData.Symbol + "\n");
                resultTextBox.AppendText("Indicator: " + data.MetaData.Indicator + "\n");
                resultTextBox.AppendText("LastRefreshed: " + data.MetaData.LastRefreshed + "\n");
                resultTextBox.AppendText("Interval: " + data.MetaData.Interval + "\n");
                resultTextBox.AppendText("TimePeriod: " + data.MetaData.TimePeriod + "\n");
                resultTextBox.AppendText("TimeZone: " + data.MetaData.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
                resultTextBox.AppendText("========================" + "\n");
                foreach (var technical in data.TechnicalIndicator)
                {
                    resultTextBox.AppendText("DX: " + technical.DX + "\n");
                    resultTextBox.AppendText("DateTime: " + technical.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
