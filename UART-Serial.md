Teensy 3.2 hat drei serielle Hardwareschnittstellen: Serial1, Serial2 und Serial3

### Serial1



RX Pin: 0 (alternativ: 21)   
TX Pin: 1 (alternativ: 5)

alternative Pins aktivieren:  

    Serial1.begin(115200);  
    CORE_PIN0_CONFIG = 0;  
    CORE_PIN1_CONFIG = 0;  
    CORE_PIN21_CONFIG = PORT_PCR_PE | PORT_PCR_PS | PORT_PCR_PFE | PORT_PCR_MUX(3);
    CORE_PIN5_CONFIG = PORT_PCR_DSE | PORT_PCR_SRE | PORT_PCR_MUX(3);



### Serial2

RX Pin: 9 (alternativ: 26)   
TX Pin: 10 (alternativ: 31)

alternative Pins aktivieren:  

    Serial2.begin(115200);  
    CORE_PIN9_CONFIG = 0;  
    CORE_PIN10_CONFIG = 0;  
    CORE_PIN26_CONFIG = PORT_PCR_PE | PORT_PCR_PS | PORT_PCR_PFE | PORT_PCR_MUX(3);
    CORE_PIN31_CONFIG = PORT_PCR_DSE | PORT_PCR_SRE | PORT_PCR_MUX(3);


### Serial3
RX Pin: 7   
TX Pin: 8

