## What DIGITAL_CURRENCY_MONTHLY does?
This API returns the monthly historical time series for a digital currency (e.g., BTC) traded on a specific market (e.g., CNY/Chinese Yuan), refreshed daily at midnight (UTC). Prices and volumes are quoted in both the market-specific currency and USD.
The related REST API documentation is [here](https://www.alphavantage.co/documentation/#currency-monthly)  

***
## Including the DIGITAL_CURRENCY_MONTHLY namespace
The very first thing to do before diving into DIGITAL_CURRENCY_MONTHLY calls is to include the right namespace.  

```

using Avapi.AvapiDIGITAL_CURRENCY_MONTHLY

```

## How to get a DIGITAL_CURRENCY_MONTHLY object?
The DIGITAL_CURRENCY_MONTHLY object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the DIGITAL_CURRENCY_MONTHLY from it.
```

...
Int_DIGITAL_CURRENCY_MONTHLY digitalcurrencymonthly = 
	connection.GetQueryObject_DIGITAL_CURRENCY_MONTHLY();

```

## Perform a DIGITAL_CURRENCY_MONTHLY Request
To perform a DIGITAL_CURRENCY_MONTHLY request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_MONTHLY Query(string symbol,
		string market,
		DIGITAL_CURRENCY_MONTHLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_DIGITAL_CURRENCY_MONTHLY Query(string symbol,
		string market,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the DIGITAL_CURRENCY_MONTHLY request.  
* **symbol**: The digital/crypto currency of your choice
* **market**: The exchange market of your choice
* **datatype [OPTIONAL]**: It is a optional value; json and csv are accepted with the following specifications: json returns the monthly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **DIGITAL_CURRENCY_MONTHLY_datatype**

**DIGITAL_CURRENCY_MONTHLY_datatype**: It is a optional value; json and csv are accepted with the following specifications: json returns the monthly time series in JSON format; csv returns the time series as a CSV (comma separated value) file.
```  

public enum DIGITAL_CURRENCY_MONTHLY_datatype
{
	none,
	json,
	csv
}

```  
  

***
## DIGITAL_CURRENCY_MONTHLY Response
The response of a DIGITAL_CURRENCY_MONTHLY request is an object that implements the **IAvapiResponse_DIGITAL_CURRENCY_MONTHLY** interface.
```

public interface IAvapiResponse_DIGITAL_CURRENCY_MONTHLY
{
    string RawData
    {
        get;
    }
    IAvapiResponse_DIGITAL_CURRENCY_MONTHLY_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_DIGITAL_CURRENCY_MONTHLY** interface has two members: RawData and Data.
* **RawData**: represents the json response in string format.
* **Data**: It represents the parsed response in an object implementing the interface **IAvapiResponse_DIGITAL_CURRENCY_MONTHLY_Content**.
  

***
## Complete Example: Display the result of a DIGITAL_CURRENCY_MONTHLY request
```

using System;
using System.IO;
using Avapi.AvapiDIGITAL_CURRENCY_MONTHLY;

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

            // Get the DIGITAL_CURRENCY_MONTHLY query object
            Int_DIGITAL_CURRENCY_MONTHLY digital_currency_monthly =
                connection.GetQueryObject_DIGITAL_CURRENCY_MONTHLY();

            // Perform the DIGITAL_CURRENCY_MONTHLY request and get the result
            IAvapiResponse_DIGITAL_CURRENCY_MONTHLY digital_currency_monthlyResponse = 
            digital_currency_monthly.Query(
                 "MSFT",
                 null,
                 Const_DIGITAL_CURRENCY_MONTHLY.DIGITAL_CURRENCY_MONTHLY_datatype.json);

            // Printout the results
            Console.WriteLine("******** RAW DATA DIGITAL_CURRENCY_MONTHLY ********");
            Console.WriteLine(digital_currency_monthlyResponse.RawData);

            Console.WriteLine("******** STRUCTURED DATA DIGITAL_CURRENCY_MONTHLY ********");
            var data = digital_currency_monthlyResponse.Data;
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
