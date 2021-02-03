From https://github.com/NVIDIA/DIGITS/blob/master/docs/API.md. Abridged.

# REST API

### Show a DatasetJob
> `/datasets/<job_id>.json`

### Creates a new ImageClassificationDatasetJob
> `/datasets/images/classification.json`

### DIGITS home page
> `/index.json`

### Returns information about each job on the server
> `/models/<job_id>.json`

### Show a ModelJob
> `/models/<job_id>.json`

### Create a new ImageClassificationModelJob
> `/models/images/classification.json`

### Classify many images and return the top 5 classifications for each
> `/models/images/classification/classify_many.json`

### Classify one image and return the top 5 classifications
> `/models/images/classification/classify_one.json`
