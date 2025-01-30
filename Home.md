## Waveform Conversion Wiki

This wiki provides content related to converting waveform data. The CHoRUS waveform data will be provided in WFDB format. 

### Standardized waveform signal labels
The signal labels used in the waveform header files need to use standardized names for the signal labels. These standardized names come from the ISO/IEEE 11073 standards. More specifically, the signal labels listed below come from [11073-10101-2020 - ISO/IEEE International Standard - Health informatics-Device interoperability-Part 10101: Point-of-care medical device communication-Nomenclature](https://ieeexplore.ieee.org/document/9184351).

#### Telemetry signals
As outlined in the SOP on [contributing waveforms](/Chorus_SOP/docs/Waveform-Data/), we are requesting a number of different types of telemetry signals. The complete list of signals being requested (in order of priority), along with the standardized signal labels are provided in this table:

| Signal Name                 | Signal Label           | Additional Details                                                                                                                        |
|-----------------------------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Electrocardiogram lead I    | MDC_ECG_LEAD_I         | Electrical activity from the right arm (-) to the left arm (+), providing a lateral view of the heart                                     |
| Electrocardiogram lead II   | MDC_ECG_LEAD_II        | Electrical activity from the right arm (-) to the left leg (+), providing an inferior view of the heart                                   |
| Electrocardiogram lead III  | MDC_ECG_LEAD_III       | Electrical activity from the left arm (-) to the left leg (+), providing an inferior view of the heart                                    |
| Electrocardiogram lead aVR  | MDC_ECG_LEAD_AVR       | Electrical activity directed towards the right arm                                                                                        |
| Electrocardiogram lead aVL  | MDC_ECG_LEAD_AVL       | Electrical activity directed towards the left arm                                                                                         |
| Electrocardiogram lead aVF  | MDC_ECG_LEAD_AVF       | Electrical activity directed towards the left leg                                                                                         |
| Electrocardiogram lead V1   | MDC_ECG_LEAD_V1        | Placed at the 4th intercostal space, right of the sternum, providing a view of right ventricular activity                                 |
| Electrocardiogram lead V2   | MDC_ECG_LEAD_V2        | Placed at the 4th intercostal space, left of the sternum, providing a view of right ventricular and septal activity                       |
| Electrocardiogram lead V3   | MDC_ECG_LEAD_V3        | Placed between V2 and V4, providing a transition between septal and anterior views                                                        |
| Electrocardiogram lead V4   | MDC_ECG_LEAD_V4        | Placed at the 5th intercostal space, midclavicular line, providing a view of anterior left ventricular activity                           |
| Electrocardiogram lead V5   | MDC_ECG_LEAD_V5        | Placed at the same horizontal level as V4, at the anterior axillary line, providing a view of lateral left ventricular activity           |
| Electrocardiogram lead V6   | MDC_ECG_LEAD_V6        | Placed at the same horizontal level as V4, at the midaxillary line, providing a view of lateral left ventricular activity                 |
| Electrocardiogram lead V7   | MDC_ECG_LEAD_V7        | Placed at the same horizontal level as V6, at the posterior axillary line, used for detecting posterior infarctions                       |
| Electrocardiogram lead V8   | MDC_ECG_LEAD_V8        | Placed at the same horizontal level as V6, at the midscapular line, providing a more posterior view                                       |
| Electrocardiogram lead V9   | MDC_ECG_LEAD_V9        | Placed at the same horizontal level as V6, at the paraspinal line, offering a view of posterior left ventricular activity                 |
| Electrocardiogram lead MCL1 | MDC_ECG_LEAD_MCL1      | A modified lead that approximates V1, used in 3-lead and 5-lead monitoring for detecting ventricular arrhythmias and bundle branch blocks |
| Electrocardiogram lead MCL6 | MDC_ECG_LEAD_MCL6      | A modified lead that approximates V6, used for lateral wall monitoring in continuous telemetry settings                                   |
| Photoplethysmogram          | MDC_PLETH*             | Blood plethysmography                                                                                                                     |
| Respiration                 | MDC_RESP*              | Breathing; method not specified                                                                                                           |
| Transthorasic impedance     | MDC_IMPED_TTHOR        | Transthoracic measurement of electrical impedance                                                                                         |
| Arterial blood pressure     | MDC_PRESS_BLD_ART_ABP  | Pressure of the blood in an artery measured as ambulatory                                                                                 |
| Central venous pressure     | MDC_PRESS_BLD_VEN_CENT | Pressure of the blood in the thoracic venae cavae                                                                                         |
| Pulmonary artery pressure   | MDC_PRESS_BLD_ART_PULM | Pressure of the blood in the pulmonary artery                                                                                             |
| End tidal CO2               | MDC_CONC_AWAY_CO2_ET   | Partial pressure of carbon dioxide in airway gas measured at the end of expiration.                                                       |
| Intracranial pressure       | MDC_PRESS_INTRA_CRAN   | Pressure inside skull                                                                                                                     |
| Ventilator                  | MDC_VENT_RESP*         | Mechanical ventilation; method not specified                                                                                              |
| Brain oxygen (rSO2)         | MDC_SAT_O2*            | General oxygen saturation                                                                                                                 |

*Needs to be double-checked as the standard isn't clear

#### Electroencephalogram signals
As outlined in the SOP on [contributing waveforms](/Chorus_SOP/docs/Waveform-Data/), we are requesting EEG signals. This table provides standardized signal labels for the signals from the 10-20 EEG standard.

| Signal Name                   | Signal Label            | Additional Details                                           |
|-------------------------------|-------------------------|--------------------------------------------------------------|
| EEG Frontal Pole Left (Fp1)   | MDC_HEAD_FRONT_POLAR_L  | Frontopolar (theta 90, phi 108)                    |
| EEG Frontal Pole Right (Fp2)  | MDC_HEAD_FRONT_POLAR_R  | Frontopolar (theta 90, phi 72)                    |
| EEG Frontal Left (F3)         | MDC_HEAD_FRONT_L_3      | Frontal (theta 64, phi 129.1)                            |
| EEG Frontal Right (F4)        | MDC_HEAD_FRONT_R_4      | Frontal (theta 64, phi 50.9)                           |
| EEG Central Midline (Fz)      | MDC_HEAD_FRONT_MID      | Frontal (theta 45, phi 90)             |
| EEG Frontal Left Outer (F7)   | MDC_HEAD_FRONT_L_7      | Frontal (theta 90, phi 144)                      |
| EEG Frontal Right Outer (F8)  | MDC_HEAD_FRONT_R_8      | Frontal (theta 90, phi 36)                     |
| EEG Central Left (C3)         | MDC_HEAD_CENT_L_3       | Central (theta 45, phi 180)                          |
| EEG Central Right (C4)        | MDC_HEAD_CENT_R_4       | Central (theta 45, phi 0)                         |
| EEG Central Midline (Cz)      | MDC_HEAD_CENT_MID       | Central (theta 0, phi 0)             |
| EEG Parietal Left (P3)        | MDC_HEAD_PARIET_L_3     | Parietal (theta 64, phi 230.9)                           |
| EEG Parietal Right (P4)       | MDC_HEAD_PARIET_R_4     | Parietal (theta 64, phi 309.1)                          |
| EEG Central Midline (Pz)      | MDC_HEAD_PARIET_MID     | Parietal (theta 45, phi 270)             |
| EEG Occipital Left (O1)       | MDC_HEAD_OCCIP_L        | Occipital (theta 90, phi 252)                          |
| EEG Occipital Right (O2)      | MDC_HEAD_OCCIP_R        | Occipital (theta 90, phi 288)                        |
| EEG Temporal Left (T3)        | MDC_HEAD_TEMPOR_L_3     | Temporal (theta 90, phi 180)                           |
| EEG Temporal Right (T4)       | MDC_HEAD_TEMPOR_R_4     | Temporal (theta 90, phi 0)                          |
| EEG Temporal Left Outer (T5)  | MDC_HEAD_TEMPOR_L_5     | Temporal (theta 90, phi 216)                 |
| EEG Temporal Right Outer (T6) | MDC_HEAD_TEMPOR_R_6     | Temporal (theta 90, phi 324)                |
| EEG Mastoid Left (A1)         | MDC_HEAD_AURIC_L        | Left ear (theta 120, phi 180)  |
| EEG Mastoid Right (A2)        | MDC_HEAD_AURIC_R        | Right ear (theta 120, phi 0) |
