## What NATR does?
This API returns the normalized average true range (NATR) values. The related REST API documentation is [here](https://www.alphavantage.co/documentation/#natr)  

***
## Including the NATR namespace
The very first thing to do before diving into NATR calls is to include the right namespace.  

```

using Avapi.AvapiNATR

```

## How to get a NATR object?
The NATR object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the NATR from it.
```

...
Int_NATR natr = 
	connection.GetQueryObject_NATR();

```

## Perform a NATR Synchronous Request
To perform a NATR request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_NATR Query(string symbol,
		NATR_interval interval,
		int time_period);

```  

2. **The request without constants**:

```

IAvapiResponse_NATR QueryPrimitive(string symbol,
		string interval,
		string time_period);

```  

## Perform an NATR Asynchronous Request
To perform an NATR asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_NATR> QueryAsync(string symbol,
		NATR_interval interval,
		int time_period);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_NATR> QueryAsync(string symbol,
		string interval,
		string time_period);

```  

### Parameters
The parameters below are needed to perform the NATR request.  
* **symbol**: The name of the equity
* **interval**: The time interval between two consecutive data points in the time series.
* **time_period**: Number of data points used to calculate each NATR value.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **NATR_interval**

**NATR_interval**: The time interval between two consecutive data points in the time series.
```  

public enum NATR_interval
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
## NATR Response
The response of a NATR request is an object that implements the **IAvapiResponse_NATR** interface.
```

public interface IAvapiResponse_NATR
{
    string RawData
    {
        get;
    }
    IAvapiResponse_NATR_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_NATR** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_NATR_Content**.
  

***
## Complete Example of a Console App: Display the result of a NATR request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiNATR;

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

            // Get the NATR query object
            Int_NATR natr =
                connection.GetQueryObject_NATR();

            // Perform the NATR request and get the result
            IAvapiResponse_NATR natrResponse = 
            natr.Query(
                 "MSFT",
                 Const_NATR.NATR_interval.n_1min,
                 10);

            // Printout the results
            Console.WriteLine("******** RAW DATA NATR ********");
            Console.WriteLine(natrResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA NATR ********");
            var data = natrResponse.Data;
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
                    Console.WriteLine("NATR: " + technical.NATR);
                    Console.WriteLine("DateTime: " + technical.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a NATR request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiNATR
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_NATR m_natr;
        private IAvapiResponse_NATR m_natrResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the NATR query object
            m_natr = m_connection.GetQueryObject_NATR();

            base.OnLoad(e);
        }

        private async void NATRAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the NATR request and get the result
            m_natrResponse = 
                await m_natr.QueryAsync(
                     "MSFT",
                     Const_NATR.NATR_interval.n_1min,
                     10);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA NATR ********" + "\n");
            resultTextBox.AppendText(m_natrResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA NATR ********" + "\n");
            var data = m_natrResponse.Data;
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
                    resultTextBox.AppendText("NATR: " + technical.NATR + "\n");
                    resultTextBox.AppendText("DateTime: " + technical.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
