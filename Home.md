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

Data have been successfully converted in labs that created PET2BIDS: 
- NRU
- NIMH  

Other sites that used and converted data with PET2BIDS  
- Martinos centre MGH, USA
- Georgia tech, USA
- Karolinska Institute, Sweden
- KCL, UK (Alessio Giacomel)
- Johannes Gutenberg University of Mainz, Germany
- Amsterdam, Netherlands
- Standford, USA
- Liege, Belgium
- Medicine University of Vienna, Austria (Matej Murgaš @murgysc) 
- Imaging Center, Tumingen (Yifan Mayr)




