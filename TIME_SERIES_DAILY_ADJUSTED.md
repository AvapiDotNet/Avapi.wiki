## What TIME_SERIES_DAILY_ADJUSTED does?
This API returns daily time series (date, daily open, daily high, daily low, daily close, daily split/dividend-adjusted close, daily volume, dividend amount, split coefficient) of the equity specified, covering up to 20 years of historical data. The most recent data point is the current trading day (updated realtime).  

***
## Including the TIME_SERIES_DAILY_ADJUSTED namespace
The very first thing to do before diving into TIME_SERIES_DAILY_ADJUSTED calls is to include the right namespace.  

```

using Avapi.AvapiTIME_SERIES_DAILY_ADJUSTED

```

## How to get a TIME_SERIES_DAILY_ADJUSTED object?
The TIME_SERIES_DAILY_ADJUSTED object is retrieved from the Connection object.  

The snippet below shows how to get the Connection object:
```

...
IAvapiConnection connection = AvapiConnection.Instance
connection.Connect("Your Alpha Vantage API Key !!!!");
...

```
Once you got the Connection object you can extract the TIME_SERIES_DAILY_ADJUSTED from it.
```

...
Int_TIME_SERIES_DAILY_ADJUSTED timeseriesdailyadjusted = 
	connection.GetQueryObject_TIME_SERIES_DAILY_ADJUSTED();

```

## Perform a TIME_SERIES_DAILY_ADJUSTED Request
To perform a TIME_SERIES_DAILY_ADJUSTED request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED Query(string symbol,
		TIME_SERIES_DAILY_ADJUSTED_outputsize outputsize [OPTIONAL],
		TIME_SERIES_DAILY_ADJUSTED_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED Query(string symbol,
		string outputsize [OPTIONAL],
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the TIME_SERIES_DAILY_ADJUSTED request.  
* **symbol**: The name of the equity of your choice
* **outputsize [OPTIONAL]**: No description available
* **datatype [OPTIONAL]**: No description available

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **TIME_SERIES_DAILY_ADJUSTED_outputsize**
* **TIME_SERIES_DAILY_ADJUSTED_datatype**

**TIME_SERIES_DAILY_ADJUSTED_outputsize**: 
```  

public enum TIME_SERIES_DAILY_ADJUSTED_outputsize
{
	none,
	compact,
	full
}

```  
**TIME_SERIES_DAILY_ADJUSTED_datatype**: 
```  

public enum TIME_SERIES_DAILY_ADJUSTED_datatype
{
	none,
	json,
	csv
}

```  
  

***
## TIME_SERIES_DAILY_ADJUSTED Response?
The response of a TIME_SERIES_DAILY_ADJUSTED request is an object that implements the **IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED** interface.
```

public interface IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED
{
    string RowData
    {
        get;
    }
    IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED** interface has two members: RowData and Data.
* **RowData**: represents the json response in string format.
* **Data**: it is not implemented yet, but it represents the parsed response in an object implementing the interface IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED_Content.
  

***
## Complete Example: Display the result of a TIME_SERIES_DAILY_ADJUSTED request
```

using System;
using System.IO;
using Avapi.AvapiTIME_SERIES_DAILY_ADJUSTED;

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

            // Get the TIME_SERIES_DAILY_ADJUSTED query object
            Int_TIME_SERIES_DAILY_ADJUSTED time_series_daily_adjusted =
                connection.GetQueryObject_TIME_SERIES_DAILY_ADJUSTED();

            // Perform the TIME_SERIES_DAILY_ADJUSTED request and get the result
            IAvapiResponse_TIME_SERIES_DAILY_ADJUSTED time_series_daily_adjustedResponse = 
            time_series_daily_adjusted.Query(
                 "MSFT",
                 Const_TIME_SERIES_DAILY_ADJUSTED.TIME_SERIES_DAILY_ADJUSTED_outputsize.compact,
                 Const_TIME_SERIES_DAILY_ADJUSTED.TIME_SERIES_DAILY_ADJUSTED_datatype.json);

            // Printout the results
            Console.WriteLine(time_series_daily_adjustedResponse.RowData);
        }
    }
}

```

