Welcome to the SageWork's Frequently Asked Questions (FAQ) page. Here we try to capture some frequently asked questions and our answers/comments about those questions.

### Underscores and Dashes Inconsistent
You may notice that DataSource and FeatureSet uuid/name examples have underscores but the model and endpoints have dashes. Yes, it’s super annoying to have one convention for DataSources and FeatureSets and another for Models and Endpoints but this is an AWS restriction and not something that SageWorks can control.

DataSources and FeatureSet: Underscores. You cannot use a dash because both classes use Athena for Storage and Athena tables names cannot have a dash.

Models and Endpoints: Dashes. You cannot use an underscores because AWS imposes a restriction on the naming.