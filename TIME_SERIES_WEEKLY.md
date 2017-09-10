## What TIME_SERIES_WEEKLY does?
This API returns weekly time series (last trading day of each week, weekly open, weekly high, weekly low, weekly close, weekly volume) of the equity specified, covering up to 20 years of historical data. The latest data point is the week that contains the current trading day (updated realtime).  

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

## Perform a TIME_SERIES_WEEKLY Request
To perform a TIME_SERIES_WEEKLY request you have 2 options:
1. **The request with constants**:

```

IAvapiResponse_TIME_SERIES_WEEKLY Query(string symbol,
		TIME_SERIES_WEEKLY_datatype datatype [OPTIONAL]);

```  

2. **The request without constants**:

```

IAvapiResponse_TIME_SERIES_WEEKLY Query(string symbol,
		string datatype [OPTIONAL]);

```  

### Parameters
The parameters below are needed to perform the TIME_SERIES_WEEKLY request.  
* **symbol**: The name of the equity of your choice
* **datatype [OPTIONAL]**: No description available

Please notice that the info above are copied from the official alphavantage documentation, that you can find [here](https://www.alphavantage.co/documentation/).  

***
## The request with constants
The request with constants implies the use of different enums:
* **TIME_SERIES_WEEKLY_datatype**

**TIME_SERIES_WEEKLY_datatype**: 
```  

public enum TIME_SERIES_WEEKLY_datatype
{
	none,
	json,
	csv
}

```  
  

***
## TIME_SERIES_WEEKLY Response?
The response of a TIME_SERIES_WEEKLY request is an object that implements the **IAvapiResponse_TIME_SERIES_WEEKLY** interface.
```

public interface IAvapiResponse_TIME_SERIES_WEEKLY
{
    string RowData
    {
        get;
    }
    IAvapiResponse_TIME_SERIES_WEEKLY_Content Data
    {
        get;
    }
}

```
The **IAvapiResponse_TIME_SERIES_WEEKLY** interface has two members: RowData and Data.
* **RowData**: represents the json response in string format.
* **Data**: it is not implemented yet, but it represents the parsed response in an object implementing the interface IAvapiResponse_TIME_SERIES_WEEKLY_Content.
  

***
## Complete Example: Display the result of a TIME_SERIES_WEEKLY request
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
            Console.WriteLine(time_series_weeklyResponse.RowData);
        }
    }
}

```

