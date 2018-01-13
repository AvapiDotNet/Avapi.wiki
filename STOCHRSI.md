## What STOCHRSI does?
This API returns the stochastic relative strength index (STOCHRSI) values. The related REST API documentation is [here](https://www.alphavantage.co/documentation/#stochrsi)  

***
## Including the STOCHRSI namespace
The very first thing to do before diving into STOCHRSI calls is to include the right namespace.  

```

using Avapi.AvapiSTOCHRSI

```

## How to get a STOCHRSI object?
The STOCHRSI object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the STOCHRSI from it.
```

...
Int_STOCHRSI stochrsi = 
	connection.GetQueryObject_STOCHRSI();

```

## Perform a STOCHRSI Synchronous Request
To perform a STOCHRSI request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_STOCHRSI Query(string symbol,
		STOCHRSI_interval interval,
		int time_period,
		STOCHRSI_series_type series_type,
		int fastkperiod [OPTIONAL],
		int fastdperiod [OPTIONAL],
		STOCHRSI_fastdmatype fastdmatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_STOCHRSI QueryPrimitive(string symbol,
		string interval,
		string time_period,
		string series_type,
		string fastkperiod [OPTIONAL],
		string fastdperiod [OPTIONAL],
		string fastdmatype [OPTIONAL]);

```  

## Perform an STOCHRSI Asynchronous Request
To perform an STOCHRSI asynchronous request you have 2 options:
1. **The request with constants**:

```

async Task<IAvapiResponse_STOCHRSI> QueryAsync(string symbol,
		STOCHRSI_interval interval,
		int time_period,
		STOCHRSI_series_type series_type,
		int fastkperiod [OPTIONAL],
		int fastdperiod [OPTIONAL],
		STOCHRSI_fastdmatype fastdmatype [OPTIONAL]);

```  

2. **The request without constants**:

```

async Task<IAvapiResponse_STOCHRSI> QueryAsync(string symbol,
		string interval,
		string time_period,
		string series_type,
		string fastkperiod [OPTIONAL],
		string fastdperiod [OPTIONAL],
		string fastdmatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the STOCHRSI request.  
* **symbol**: The name of the equity
* **interval**: The time interval between two consecutive data points in the time series.
* **time_period**: Number of data points used to calculate each STOCHRSI value
* **series_type**: The price type in the time series. The types supported are: close, open, high, low
* **fastkperiod [OPTIONAL]**: It is a optional value; positive integers are accepted. By default, fastkperiod=5
* **fastdperiod [OPTIONAL]**: It is a optional value; positive integers are accepted. By default, fastkperiod=5
* **fastdmatype [OPTIONAL]**: Moving average type for the fastd moving average, it is a optional value. By default: fastdmatype=0, check the Alphavantage documentation for the mapping. 

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **STOCHRSI_interval**
* **STOCHRSI_series_type**
* **STOCHRSI_fastdmatype**

**STOCHRSI_interval**: The time interval between two consecutive data points in the time series.
```  

public enum STOCHRSI_interval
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
**STOCHRSI_series_type**: The price type in the time series. The types supported are: close, open, high, low
```  

public enum STOCHRSI_series_type
{
	none,
	close,
	open,
	high,
	low
}

```  
**STOCHRSI_fastdmatype**: Moving average type for the fastd moving average, it is a optional value. By default: fastdmatype=0, check the Alphavantage documentation for the mapping. 
```  

public enum STOCHRSI_fastdmatype
{
	none,
	n_0,
	n_1,
	n_2,
	n_3,
	n_4,
	n_5,
	n_6,
	n_7,
	n_8
}

```  
  

***
## STOCHRSI Response
The response of a STOCHRSI request is an object that implements the **IAvapiResponse_STOCHRSI** interface.
```

public interface IAvapiResponse_STOCHRSI
{
    string RawData
    {
        get;
    }
    IAvapiResponse_STOCHRSI_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_STOCHRSI** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_STOCHRSI_Content**.
  

***
## Complete Example of a Console App: Display the result of a STOCHRSI request by using the method **Query** (synchronous request)
```

using System;
using System.IO;
using Avapi.AvapiSTOCHRSI;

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

            // Get the STOCHRSI query object
            Int_STOCHRSI stochrsi =
                connection.GetQueryObject_STOCHRSI();

            // Perform the STOCHRSI request and get the result
            IAvapiResponse_STOCHRSI stochrsiResponse = 
            stochrsi.Query(
                 "MSFT",
                 Const_STOCHRSI.STOCHRSI_interval.n_1min,
                 10,
                 Const_STOCHRSI.STOCHRSI_series_type.close,
                 10,
                 10,
                 Const_STOCHRSI.STOCHRSI_fastdmatype.n_0);

            // Printout the results
            Console.WriteLine("******** RAW DATA STOCHRSI ********");
            Console.WriteLine(stochrsiResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA STOCHRSI ********");
            var data = stochrsiResponse.Data;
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
                Console.WriteLine("FastKPeriod: " + data.MetaData.FastKPeriod);
                Console.WriteLine("FastDPeriod: " + data.MetaData.FastDPeriod);
                Console.WriteLine("FastDMAType: " + data.MetaData.FastDMAType);
                Console.WriteLine("SeriesType: " + data.MetaData.SeriesType);
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var technical in data.TechnicalIndicator)
                {
                    Console.WriteLine("FastK: " + technical.FastK);
                    Console.WriteLine("FastD: " + technical.FastD);
                    Console.WriteLine("DateTime: " + technical.DateTime);
                    Console.WriteLine("========================");
                }
            }
        }
    }
}

```
## Complete Example of a Windows Form App: Display the result of a STOCHRSI request by using the method **QueryAsync** (asynchronous request)
```

using Avapi;
using Avapi.AvapiSTOCHRSI
using System;
using System.Windows.Forms;

namespace WindowsFormsApp1
{
    public partial class Form1 : Form
    {
        private IAvapiConnection m_connection = AvapiConnection.Instance;
        private Int_STOCHRSI m_stochrsi;
        private IAvapiResponse_STOCHRSI m_stochrsiResponse;

        public Form1()
        {
            InitializeComponent();
        }

        protected override void OnLoad(EventArgs e)
        {
            // Set up the connection and pass the API_KEY provided by alphavantage.co
            m_connection.Connect("Your Alpha Vantage Key");

            // Get the STOCHRSI query object
            m_stochrsi = m_connection.GetQueryObject_STOCHRSI();

            base.OnLoad(e);
        }

        private async void STOCHRSIAsyncButton_Click(object sender, EventArgs e)
        {
            // Perform the STOCHRSI request and get the result
            m_stochrsiResponse = 
                await m_stochrsi.QueryAsync(
                     "MSFT",
                     Const_STOCHRSI.STOCHRSI_interval.n_1min,
                     10,
                     Const_STOCHRSI.STOCHRSI_series_type.close,
                     10,
                     10,
                     Const_STOCHRSI.STOCHRSI_fastdmatype.n_0);

             // Show the results
            resultTextBox.AppendText("******** RAW DATA STOCHRSI ********" + "\n");
            resultTextBox.AppendText(m_stochrsiResponse.RawData + "\n");

            resultTextBox.AppendText("******** STRUCTURED DATA STOCHRSI ********" + "\n");
            var data = m_stochrsiResponse.Data;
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
                resultTextBox.AppendText("FastKPeriod: " + data.MetaData.FastKPeriod + "\n");
                resultTextBox.AppendText("FastDPeriod: " + data.MetaData.FastDPeriod + "\n");
                resultTextBox.AppendText("FastDMAType: " + data.MetaData.FastDMAType + "\n");
                resultTextBox.AppendText("SeriesType: " + data.MetaData.SeriesType + "\n");
                resultTextBox.AppendText("TimeZone: " + data.MetaData.TimeZone + "\n");
                resultTextBox.AppendText("========================" + "\n");
                resultTextBox.AppendText("========================" + "\n");
                foreach (var technical in data.TechnicalIndicator)
                {
                    resultTextBox.AppendText("FastK: " + technical.FastK + "\n");
                    resultTextBox.AppendText("FastD: " + technical.FastD + "\n");
                    resultTextBox.AppendText("DateTime: " + technical.DateTime + "\n");
                    resultTextBox.AppendText("========================" + "\n");
                }
            }
        }
    }
}

```
