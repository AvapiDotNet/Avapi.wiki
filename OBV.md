## What OBV does?
This API returns the on balance volume (OBV) values. The related REST API documentation is [here](https://www.alphavantage.co/documentation/#obv)  

***
## Including the OBV namespace
The very first thing to do before diving into OBV calls is to include the right namespace.  

```

using Avapi.AvapiOBV

```

## How to get a OBV object?
The OBV object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the OBV from it.
```

...
Int_OBV obv = 
	connection.GetQueryObject_OBV();

```

## Perform a OBV Synchronous Request
To perform a OBV request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_OBV Query(string symbol,
		OBV_interval interval);

```  

2. **The request without constants**:

```

IAvapiResponse_OBV QueryPrimitive(string symbol,
		string interval);

```  

## Perform an OBV Asynchronous Request
To perform an OBV asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_OBV> QueryAsync(string symbol,
		OBV_interval interval);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_OBV> QueryAsync(string symbol,
		string interval);

```  

### Parameters
The parameters below are needed to perform the OBV request.  
* **symbol**: The name of the equity
* **interval**: The time interval between two consecutive data points in the time series.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **OBV_interval**

**OBV_interval**: The time interval between two consecutive data points in the time series.
```  

public enum OBV_interval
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
## OBV Response
The response of a OBV request is an object that implements the **IAvapiResponse_OBV** interface.
```

public interface IAvapiResponse_OBV
{
    string RawData
    {
        get;
    }
    IAvapiResponse_OBV_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_OBV** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_OBV_Content**.
  

***
## Complete Example of a Console App: Display the result of a OBV request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiOBV;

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

            // Get the OBV query object
            Int_OBV obv =
                connection.GetQueryObject_OBV();

            // Perform the OBV request and get the result
            IAvapiResponse_OBV obvResponse = 
            obv.Query(
                 "MSFT",
                 Const_OBV.OBV_interval.n_1min);

            // Printout the results
            Console.WriteLine("******** RAW DATA OBV ********");
            Console.WriteLine(obvResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA OBV ********");
            var data = obvResponse.Data;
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
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var technical in data.TechnicalIndicator)
                {
                    Console.WriteLine("OBV: " + technical.OBV);
                    Console.WriteLine("DateTime: " + technical.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a OBV request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiOBV
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_OBV m_obv;
        private IAvapiResponse_OBV m_obvResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the OBV query object
            m_obv = m_connection.GetQueryObject_OBV();

            base.OnLoad(e);
        }

        private async void OBVAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the OBV request and get the result
            m_obvResponse = 
                await m_obv.QueryAsync(
                     "MSFT",
                     Const_OBV.OBV_interval.n_1min);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA OBV ********" + "\n");
            resultTextBox.AppendText(m_obvResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA OBV ********" + "\n");
            var data = m_obvResponse.Data;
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
                resultTextBox.AppendText("TimeZone: " + data.MetaData.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
                resultTextBox.AppendText("========================" + "\n");
                foreach (var technical in data.TechnicalIndicator)
                {
                    resultTextBox.AppendText("OBV: " + technical.OBV + "\n");
                    resultTextBox.AppendText("DateTime: " + technical.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
