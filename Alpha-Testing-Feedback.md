The page captures feedback from our Alpha Users. We are extremely thankful for their involvement in the SageWorks project and their feedback will help drive future development efforts.

## SageWorks Dashboard: DataSources SubPage

<img width="700" alt="Screenshot 2023-05-25 at 11 12 40 AM" src="https://github.com/SuperCowPowers/sageworks/assets/4806709/05b25c20-622e-46c8-923e-64380d3473ec">

<img width="100" alt="Screenshot 2023-05-25 at 10 55 58 AM" src="https://github.com/SuperCowPowers/sageworks/assets/4806709/22a4de94-edac-4624-8a15-5c00b84dd559">

### General Review
The general takeaway was that the customer liked the overview/drill down nature of the web interface. They liked the violin plots of the numeric fields and the break out of unique values for the string/categorical fields. Also showing the numerical fields that had NO variance (like DNS version) was helpful because then we'd exclude those columns when making the SageWorks FeatureSet.

### Suggestions for Improvements
The customer really liked the seeing the 'least common' value for attributes like 'NULL' in `dns_rrtype` and the uncommon values in `dns_flags` and `dns_rcode`. BUT... they wanted to be able to 'click' those things and automatically be shown the rows from their data had those values. So if they clicked on a particular value that would become a query `select * from data_table where column = value`

### Options for when user clicks on values
1. Pops up a new Athena windows with that query pre-loaded (don't know how to do this yet)
1. Interface brings up a new table component (like the sample rows in the middle) and show the results right there....

The customer has expressed that BOTH options would be useful... New Athena Window is more powerful/flexible.. and the new table option is easy/fast.

### Tickets
- 


