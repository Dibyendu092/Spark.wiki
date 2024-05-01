
# CSV,        READ DATA        TRANSFORM DATA            WRITE DATA            Parquest
# JSON,                                                                      AVARO
# XML                                                                        Delta
#                                                                            JDBC
#            Dataframe reader   Dataframer             Dataframe writer
#            API                API                    API

#                              Data types
#                              Row
#                              col
#                              Funtion
#                              Window
#                              Grouping

In any kind of ETL data processing, we have some input data, and the input data can be in files with various formats such as CSV, JSON, etc., or in tables or even in real time streams.

The ingestion process usually reads the data, does the necessary transformations such as applying schemas,fixing data quality issues, performing aggregations and then once it's been transformed, writes into an output storage. Again, the output storage could be in file stores, databases or in streams.

Spark provides a DataFrame Reader API to be able to read from a range of data sources and file formats.

Similarly, it provides a range of DataFrame APIs to be able to transform our data.

And finally, Spark also provides a DataFrame Writer API that provides the ability to write data to various data sources and in range of file formats.

So we'll use these DataFrame Reader API, DataFrame API and the DataFrame Writer API extensively in



I've split the Data Ingestion into three sections.

In this section we'll focus on processing CSV files.

In the next one, we'll focus on processing the JSON files and the following one will be focused on

processing split CSV as well as the JSON files.