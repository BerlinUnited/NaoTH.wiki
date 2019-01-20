## Compile protobuf with visual studio 2013
- use protobuf-fix-v3.4.1 folder  
- disable all cmake protobuf flags  
- For the libprotobuf project set Debug Information Format to none  
- For the libprotobuf project set Optimization to /O2  
- For the libprotobuf project set Basic Runtime Checks to default  

## Compile protobuf for nao
- TODO check if correct options were set

## Create toolchain archives for public repo
- add a tag and push it to the github repos  
- go to the github repos and download the tar.gz file for the newly created tag  
- append the downloaded tar.gz files to the release tag of the public naoth repo  