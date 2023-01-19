# Welcome to the PET2BIDS wiki!

## Documentation

The documentation is right there in the main [README.md](https://github.com/openneuropet/PET2BIDS/blob/main/README.md) with more details for each language specific application: python [README.md](https://github.com/openneuropet/PET2BIDS/tree/main/pypet2bids/pypet2bids) and matlab [Readme.md](https://github.com/openneuropet/PET2BIDS/blob/main/matlab/Readme.md).

Similar documentation with examples is also online @ https://pet2bids.readthedocs.io/en/latest/

## Validation and user testing

### Our testing set

#### ecat validator

For data that use [ECAT format](http://www.turkupetcentre.net/petanalysis/format_image_ecat.html), we have validated our tools by creating an ecat synthetic data using [golden_ecat.py](..pypet2bids/pypet2bids/golden_ecat.py) allowing to write data with known values and making sure headers and data are read properly. More information can be found in our repository [here](https://github.com/openneuropet/PET2BIDS/edit/main/ecat_validation/Readme.md).

#### phantom data

We have collected phantoms data and tested conversion for the following PET scanners:
- GE Advance
- GE Discovery
- GE Signa
- Philips Gemini
- Philips Ingenuity
- Philips Vereos
- Siemens Biograph
- Siemens HRRT

### Testing sites

Data have been successfully converted in the labs that created PET2BIDS: 
- [Neurobiology Research Unit](https://nru.dk/), Copenhagen, Denmark
- [NIMH, PET Neuroimaging Sciences](https://www.nimh.nih.gov/research/research-conducted-at-nimh/research-areas/clinics-and-labs/mib/spns), USA

Other sites that used and converted data with PET2BIDS  
- Martinos centre MGH, USA (Paul Wighton, @pwighton)
- Georgia tech, Center for Translational Research in Neuroimaging and Data Science, USA (Cyrus Eierud, @DrCyPhi)
- Karolinska Institute, Sweden (Granville Matheson, @mathesong)
- King's College London, Molecular Neuroimaging research group, UK (Alessio Giacomel, @alegiac95)
- Johannes Gutenberg University of Mainz, Germany (Gabriel Gonzalez-Escamilla, @GGonEsc)
- Amsterdam UMC, Netherlands (Maqsood Yaqub)
- Liege, Belgium (Arianna Sala)
- Medicine University of Vienna, Austria (Matej Murgaš @murgysc) 
- Imaging Center, Tumingen (Yifan Mayr)




