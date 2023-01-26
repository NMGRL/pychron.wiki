### PyScript

## Procedures
Any pyscript placed in your `scripts\procedures` directory will be executable from the `Procedures` menu. Procedures are usefully for for learning pyscripts, debugging your valve sequences, and for running convienent valve sequences such as loading an "air" into the mass spectrometer.
## Automated Runs
Automated runs are a collections of 4 pyscripts
1. `extraction`
2. `measurement`
3. `post_equilibration`
4. `post_measurement`

### Extraction

You can accomplish almost everything you need for extraction with `open`, `close`, `sleep` and `info`.  


```
def main():
   info('this is an example extraction script')
   n = 5
   vname = 'V1'
   for i in range(n):
       open(vname)
       sleep(3)
       close(vname)
       sleep(3)

   info(f'cycling valve {vname} {n} times complete')
```
### Measurement


<!---

Pychron accepts written instructions in a variant of Python called PyScript. You can use all of pythons familiar syntax and semantics when creating procedures, in addition to commands specific to Pychron.

## Procedures
A procedure is a stand alone script of instructions for Pychron to interpret. Examples include: actuating a series of valves, changing cryostat setpoints, reading gauges, etc. Just about any functionality is able to be executed via procedures (apart from spectrometer controls). They are a very useful tool for testing procedures or preparing the line for a specific setup.

Below is an example procedure:

```
 def main():
    info('Test Procedure')
    set_cryo(120, device_name='Chilly', block=2)
    close('V10')
    close('V11')
    open('V13')
    sleep(3)
    
    info('Filling Pipette')
    open('V5')
    info('Equilibrating | 2 minute')
    sleep(120)
    close('V5')
```
`info('TEXT')` - Will print the text in quotations to the console.


    pressure = store_manometer_pressure()
    info('Baraton pressure={}'.format(pressure))