In order for spreadsheets to be uploaded into the database they must meet the following requirements:

- Be a `.xlsx` file
- Have a sheet named `PA-rights` (case insensitive)
- Have a package name in cell A1
- Have the following column headers in Row 3 (case sensitive, but in any order):
   - The name of the configured school
   - title
   - title_id
   - print_issn
   - online_issn
   - has_former_title
   - has_succeeding_title
   - agreement_code
   - year
   - collection_name
   - title_metadata_last_modified

If the sheet doesn't meet these specific requirements then an error message will be returned highlighting the specific problem.

**Note:** Sheets coming from the CRKN URL are assumed to be valid spreadsheets.