# Handling Data Types with pd_read_csv_kwargs
When exporting data from REDCap using the export_records and get_report methods, you can now specify additional keyword arguments to handle the data types of your exported data. This is achieved through the pd_read_csv_kwargs parameter, which allows you to pass a dictionary of keyword arguments to pandas.read_csv.

## Using `dtype` to Assign Data Types

One common use case for `pd_read_csv_kwargs` is to specify the data type of specific columns in your exported data. For example, you may want to ensure that a column like `participant_study_id` is exported as a string, rather than being automatically converted to a numeric type.
Here's an example of how you can use `pd_read_csv_kwargs` to achieve this:
```python
export_records(pd_read_csv_kwargs={'dtype':{'participant_study_id': str}})
```

In this example, we're passing a dictionary to pd_read_csv_kwargs with a single key-value pair: dtype. The value of dtype is another dictionary that specifies the data type for the participant_study_id column. By setting this to str, we ensure that the values in this column are exported as strings, rather than being converted to a numeric type.

## Supported Methods

The pd_read_csv_kwargs parameter is supported by the following methods:
* get_logs()
* get_metadata()
* export_records()
* get_report()
* get_participant_list()

## Benefits of using pd_read_csv_kwargs

By using pd_read_csv_kwargs to customize the CSV export process, you can:
* Ensure that sensitive data, like participant IDs, are exported in a format that preserves their original data type
* Avoid issues with automatic data type conversion, which can lead to errors or unexpected behavior downstream
* Take advantage of pandas' robust data type handling capabilities to fine-tune your exported data

## Example Use Cases

Here are some additional examples of how you can use pd_read_csv_kwargs to handle data types:
* Exporting a column as a numeric type: pd_read_csv_kwargs={'dtype':{'numeric_column': int}}

We hope this feature helps you to work more efficiently and effectively with your REDCap data!