# Troubleshooting


### My .CGO format data conversion has some problems

Check if your data uses commas instead of dots (only dots are supported)

<pre>
// bad data
2295027     
683,099976 880,200012 5544,700195
704,700012 879,400024 5538,500000

// good data
2295027   
683.099976 880.200012 5544.700195
704.700012 879.400024 5538.500000
</pre>