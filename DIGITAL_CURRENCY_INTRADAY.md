## What DIGITAL_CURRENCY_INTRADAY does?
This API returns the realtime intraday time series (in 5-minute intervals) for any digital currency (e.g., BTC) traded on a specific market (e.g., CNY/Chinese Yuan). Prices and volumes are quoted in both the market-specific currency and USD.
The related REST API documentation is [here](https://www.alphavantage.co/documentation/#currency-intraday)  

***
## Including the DIGITAL_CURRENCY_INTRADAY namespace
The very first thing to do before diving into DIGITAL_CURRENCY_INTRADAY calls is to include the right namespace.  

```

using Avapi.AvapiDIGITAL_CURRENCY_INTRADAY

```

## How to get a DIGITAL_CURRENCY_INTRADAY object?
The DIGITAL_CURRENCY_INTRADAY object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the DIGITAL_CURRENCY_INTRADAY from it.
```

...
Int_DIGITAL_CURRENCY_INTRADAY digitalcurrencyintraday = 
	connection.GetQueryObject_DIGITAL_CURRENCY_INTRADAY();

```

## Perform a DIGITAL_CURRENCY_INTRADAY Request
To perform a DIGITAL_CURRENCY_INTRADAY request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_INTRADAY Query(string symbol,
		string market,
		DIGITAL_CURRENCY_INTRADAY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_INTRADAY Query(string symbol,
		string market,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the DIGITAL_CURRENCY_INTRADAY request.  
* **symbol**: The digital/crypto currency of your choice
* **market**: The exchange market of your choice
* **datatype [OPTIONAL]**: It is a optional value; json and csv are accepted with the following specifications: json returns the intraday time series in JSON format; csv returns the time series as a CSV (comma separated value) file.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **DIGITAL_CURRENCY_INTRADAY_datatype**

**DIGITAL_CURRENCY_INTRADAY_datatype**: It is a optional value; json and csv are accepted with the following specifications: json returns the intraday time series in JSON format; csv returns the time series as a CSV (comma separated value) file.
```  

public enum DIGITAL_CURRENCY_INTRADAY_datatype
{
	none,
	json,
	csv
}

```  
  

***
## DIGITAL_CURRENCY_INTRADAY Response
The response of a DIGITAL_CURRENCY_INTRADAY request is an object that implements the **IAvapiResponse_DIGITAL_CURRENCY_INTRADAY** interface.
```

public interface IAvapiResponse_DIGITAL_CURRENCY_INTRADAY
{
    string RawData
    {
        get;
    }
    IAvapiResponse_DIGITAL_CURRENCY_INTRADAY_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_DIGITAL_CURRENCY_INTRADAY** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_DIGITAL_CURRENCY_INTRADAY_Content**.
  

***
## Complete Example: Display the result of a DIGITAL_CURRENCY_INTRADAY request
```

using System;
using System.IO;
using Avapi.AvapiDIGITAL_CURRENCY_INTRADAY;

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

            // Get the DIGITAL_CURRENCY_INTRADAY query object
            Int_DIGITAL_CURRENCY_INTRADAY digital_currency_intraday =
                connection.GetQueryObject_DIGITAL_CURRENCY_INTRADAY();

            // Perform the DIGITAL_CURRENCY_INTRADAY request and get the result
            IAvapiResponse_DIGITAL_CURRENCY_INTRADAY digital_currency_intradayResponse = 
            digital_currency_intraday.Query(
                 "MSFT",
                 null,
                 Const_DIGITAL_CURRENCY_INTRADAY.DIGITAL_CURRENCY_INTRADAY_datatype.json);

            // Printout the results
            Console.WriteLine("******** RAW DATA DIGITAL_CURRENCY_INTRADAY ********");
            Console.WriteLine(digital_currency_intradayResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA DIGITAL_CURRENCY_INTRADAY ********");
            var data = digital_currency_intradayResponse.Data;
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
                Console.WriteLine("Interval: " + data.MetaData.Interval);
                Console.WriteLine("LastRefreshed: " + data.MetaData.LastRefreshed);
                Console.WriteLine("TimeZone: " + data.MetaData.TimeZone);
                Console.WriteLine("========================");
                Console.WriteLine("========================");
                foreach (var timeseries in data.TimeSeries)
                {
                    Console.WriteLine("Price: " + timeseries.Price);
                    Console.WriteLine("PriceUSD: " + timeseries.PriceUSD);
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
