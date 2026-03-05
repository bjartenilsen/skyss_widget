# Kravdokument: Skyss Bussavganger Widget

## Introduksjon

Denne funksjonen skal vise sanntids bussavganger fra Skyss for et forhåndskonfigurert busstopp som en Android home screen widget. Widgeten skal vise kommende avganger med relevant informasjon som linjenummer, destinasjon og avgangstid, og oppdatere seg automatisk uten at brukeren trenger å åpne en app.

## Ordliste

- **Skyss_API**: Skyss sitt offentlige API for å hente sanntids kollektivtransportdata
- **Busstopp**: En fysisk holdeplass hvor busser stopper for å plukke opp og slippe av passasjerer
- **Avgang**: En planlagt eller sanntids bussavgang fra et busstopp
- **Widget**: Android home screen widget som viser avgangsinformasjon
- **Konfigurasjon_Activity**: Android activity som åpnes for å konfigurere widgeten
- **Bruker**: Person som bruker Android-widgeten
- **Quay**: En spesifikk plattform eller kai ved et busstopp (identifisert med NSR:Quay ID)
- **Linje**: En busslinje identifisert med et linjenummer (f.eks. 15, 46)
- **Retning**: Kjøreretning for en busslinje (inngående eller utgående)
- **Oppdateringsfrekvens**: Tidsintervall mellom automatiske oppdateringer av avganger
- **Visningsmodus**: Presentasjonsmodus for avgangsinformasjon (f.eks. TERMINAL)
- **Fargetema**: Visuelt tema for widgeten (mørkt eller lyst)
- **Widget_Instance**: En spesifikk instans av widgeten på brukerens home screen

## Krav

### Krav 1: Widget-plassering

**User Story:** Som en bruker vil jeg kunne legge til widgeten på min home screen, slik at jeg enkelt kan se bussavganger.

#### Akseptansekriterier

1. THE Widget SHALL be available in the Android widget picker
2. WHEN the Bruker adds the Widget to home screen, THE Widget SHALL display a placeholder until configured
3. THE Widget SHALL support standard Android widget sizes (minimum 2x2 grid cells)
4. THE Widget SHALL adapt its layout to the available space on home screen

### Krav 2: Initial widget-konfigurasjon

**User Story:** Som en bruker vil jeg konfigurere widgeten første gang jeg legger den til, slik at den viser riktig busstopp.

#### Akseptansekriterier

1. WHEN the Bruker adds a new Widget_Instance, THE Widget SHALL launch Konfigurasjon_Activity
2. THE Konfigurasjon_Activity SHALL provide a search interface for bus stops
3. WHEN the Bruker enters a search query, THE Konfigurasjon_Activity SHALL send the query to Skyss_API
4. WHEN Skyss_API returns search results, THE Konfigurasjon_Activity SHALL display a list of matching Busstopp names
5. WHEN the Bruker selects a Busstopp, THE Konfigurasjon_Activity SHALL store the Busstopp identifier for the Widget_Instance
6. WHEN configuration is complete, THE Konfigurasjon_Activity SHALL close and the Widget SHALL display departures
7. IF the Bruker cancels configuration, THEN THE Widget SHALL not be added to home screen

### Krav 3: Rekonfigurere eksisterende widget

**User Story:** Som en bruker vil jeg kunne endre innstillingene til en eksisterende widget, slik at jeg kan justere hvilke avganger som vises.

#### Akseptansekriterier

1. WHEN the Bruker taps on the Widget, THE Widget SHALL launch Konfigurasjon_Activity for that Widget_Instance
2. THE Konfigurasjon_Activity SHALL load and display current settings for the Widget_Instance
3. WHEN the Bruker modifies settings, THE Konfigurasjon_Activity SHALL save the updated configuration
4. WHEN the Bruker closes Konfigurasjon_Activity, THE Widget SHALL refresh with the new settings

### Krav 4: Hent sanntids avganger

**User Story:** Som en bruker vil jeg at widgeten viser sanntids avganger for det konfigurerte bussstoppet, slik at jeg vet når neste buss kommer.

#### Akseptansekriterier

1. WHEN a Widget_Instance is configured, THE Widget SHALL request departure data from Skyss_API
2. THE Widget SHALL fetch departures for the next 60 minutes
3. WHEN Skyss_API returns departure data, THE Widget SHALL parse the response into Avgang objects
4. IF Skyss_API returns an error, THEN THE Widget SHALL display an error indicator
5. IF the network connection fails, THEN THE Widget SHALL display a connection error indicator
6. THE Widget SHALL cache the last successful departure data

### Krav 5: Vis avgangsinformasjon i widget

**User Story:** Som en bruker vil jeg se detaljert informasjon om hver avgang direkte på home screen, slik at jeg kan planlegge reisen min uten å åpne en app.

#### Akseptansekriterier

1. FOR EACH Avgang, THE Widget SHALL display the line number
2. FOR EACH Avgang, THE Widget SHALL display the destination
3. FOR EACH Avgang, THE Widget SHALL display the departure time
4. WHEN departure time is available in real-time, THE Widget SHALL display the real-time value
5. WHEN only scheduled departure time is available, THE Widget SHALL display the scheduled time
6. THE Widget SHALL sort departures by departure time in ascending order
7. THE Widget SHALL display the Busstopp name at the top of the widget
8. WHERE space is limited, THE Widget SHALL display a minimum of 3 departures
9. WHERE space allows, THE Widget SHALL display up to 10 departures

### Krav 6: Oppdater avganger automatisk

**User Story:** Som en bruker vil jeg at widgeten oppdateres automatisk med konfigurerbar frekvens, slik at jeg alltid ser oppdatert informasjon på home screen.

#### Akseptansekriterier

1. THE Widget SHALL refresh departure data at the configured Oppdateringsfrekvens
2. THE Widget SHALL support Oppdateringsfrekvens values between 60 seconds and 1800 seconds
3. WHERE no Oppdateringsfrekvens is configured, THE Widget SHALL use 300 seconds as default
4. WHEN the Widget refreshes data, THE Widget SHALL request updated departures from Skyss_API
5. WHEN new departure data is received, THE Widget SHALL update the displayed departures
6. IF a refresh fails, THEN THE Widget SHALL keep displaying the previous departure data
7. THE Widget SHALL use Android WorkManager for scheduling periodic updates
8. WHEN device battery is low, THE Widget SHALL respect Android battery optimization settings

### Krav 7: Manuell oppdatering

**User Story:** Som en bruker vil jeg kunne oppdatere widgeten manuelt, slik at jeg kan få fersk informasjon umiddelbart når jeg ønsker det.

#### Akseptansekriterier

1. THE Widget SHALL provide a refresh button visible on the widget
2. WHEN the Bruker taps the refresh button, THE Widget SHALL request updated departures from Skyss_API
3. WHILE refreshing, THE Widget SHALL display a loading indicator
4. WHEN new data is received, THE Widget SHALL update the displayed departures and hide the loading indicator
5. IF the refresh fails, THEN THE Widget SHALL display an error indicator briefly

### Krav 8: Håndter tomme resultater

**User Story:** Som en bruker vil jeg få tydelig beskjed i widgeten hvis det ikke er noen avganger, slik at jeg forstår situasjonen.

#### Akseptansekriterier

1. WHEN Skyss_API returns zero departures for a Busstopp, THE Widget SHALL display a message indicating no departures are available
2. THE Widget SHALL distinguish between no departures and API errors in the displayed message

### Krav 9: API-integrasjon

**User Story:** Som en utvikler vil jeg at widgeten kommuniserer korrekt med Skyss API, slik at data hentes og behandles riktig.

#### Akseptansekriterier

1. THE Widget SHALL use HTTPS for all requests to Skyss_API
2. THE Widget SHALL include appropriate headers as required by Skyss_API documentation
3. WHEN Skyss_API returns data, THE Widget SHALL parse the JSON response
4. IF the JSON response is malformed, THEN THE Widget SHALL handle the parsing error gracefully
5. THE Widget SHALL respect rate limits specified by Skyss_API
6. THE Widget SHALL implement appropriate timeout values for network requests (maximum 30 seconds)

### Krav 10: Filtrer avganger etter plattform

**User Story:** Som en bruker vil jeg kunne filtrere avganger etter spesifikke plattformer (quays) i widget-konfigurasjonen, slik at widgeten kun viser avganger fra den plattformen jeg står ved.

#### Akseptansekriterier

1. THE Konfigurasjon_Activity SHALL support filtering departures by Quay identifier (NSR:Quay format)
2. WHERE Quay filters are configured for a Widget_Instance, THE Widget SHALL only display departures matching the specified Quay identifiers
3. WHERE no Quay filters are configured, THE Widget SHALL display departures from all Quay identifiers at the Busstopp
4. THE Konfigurasjon_Activity SHALL allow multiple Quay identifiers to be selected simultaneously
5. WHEN Quay filters are applied, THE Widget SHALL include the Quay filter parameters in requests to Skyss_API
6. THE Widget SHALL persist Quay filter settings for each Widget_Instance

### Krav 11: Filtrer avganger etter linje og retning

**User Story:** Som en bruker vil jeg kunne filtrere avganger etter spesifikke linjer og retninger i widget-konfigurasjonen, slik at widgeten kun viser de bussene jeg er interessert i.

#### Akseptansekriterier

1. THE Konfigurasjon_Activity SHALL support filtering departures by Linje number
2. THE Konfigurasjon_Activity SHALL support filtering departures by Retning (inbound or outbound)
3. WHERE Linje filters are configured for a Widget_Instance, THE Widget SHALL only display departures matching the specified Linje numbers
4. WHERE Retning filters are configured for a Widget_Instance, THE Widget SHALL only display departures matching the specified Retning
5. THE Konfigurasjon_Activity SHALL allow multiple Linje numbers to be selected simultaneously
6. WHERE no Linje or Retning filters are configured, THE Widget SHALL display all departures
7. WHEN Linje or Retning filters are applied, THE Widget SHALL include the filter parameters in requests to Skyss_API
8. THE Widget SHALL persist Linje and Retning filter settings for each Widget_Instance

### Krav 12: Konfigurerbar oppdateringsfrekvens

**User Story:** Som en bruker vil jeg kunne konfigurere hvor ofte widgeten oppdateres, slik at jeg kan balansere mellom databruk, batteriforbruk og aktualitet.

#### Akseptansekriterier

1. THE Konfigurasjon_Activity SHALL provide an interface for configuring Oppdateringsfrekvens
2. THE Konfigurasjon_Activity SHALL allow Bruker to select Oppdateringsfrekvens values between 60 and 1800 seconds
3. WHEN Bruker changes Oppdateringsfrekvens for a Widget_Instance, THE Widget SHALL apply the new value immediately
4. THE Widget SHALL persist the configured Oppdateringsfrekvens for each Widget_Instance
5. THE Konfigurasjon_Activity SHALL display the current Oppdateringsfrekvens value

### Krav 13: Visningsmodus

**User Story:** Som en bruker vil jeg kunne velge visningsmodus for avgangsinformasjon i widgeten, slik at presentasjonen passer mitt bruksområde.

#### Akseptansekriterier

1. THE Widget SHALL support TERMINAL Visningsmodus for departure display
2. WHERE TERMINAL Visningsmodus is selected, THE Widget SHALL display departures in a format similar to physical terminal displays
3. THE Konfigurasjon_Activity SHALL provide an interface for selecting Visningsmodus
4. THE Widget SHALL persist the selected Visningsmodus for each Widget_Instance
5. WHEN Bruker changes Visningsmodus, THE Widget SHALL update the departure display immediately

### Krav 14: Fargetema

**User Story:** Som en bruker vil jeg kunne velge mellom mørkt og lyst fargetema for widgeten, slik at den er behagelig å se på i ulike lysforhold og passer med min home screen.

#### Akseptansekriterier

1. THE Widget SHALL support dark Fargetema
2. THE Widget SHALL support light Fargetema
3. THE Konfigurasjon_Activity SHALL provide an interface for selecting Fargetema
4. WHEN Bruker selects a Fargetema for a Widget_Instance, THE Widget SHALL apply the theme immediately
5. THE Widget SHALL persist the selected Fargetema for each Widget_Instance
6. WHERE no Fargetema is configured, THE Widget SHALL use the system default theme

### Krav 15: Multiple widget-instanser

**User Story:** Som en bruker vil jeg kunne legge til flere instanser av widgeten på home screen, slik at jeg kan følge avganger fra flere forskjellige busstopp samtidig.

#### Akseptansekriterier

1. THE Widget SHALL support multiple Widget_Instance objects on the same device
2. EACH Widget_Instance SHALL maintain independent configuration settings
3. EACH Widget_Instance SHALL maintain independent Busstopp selection
4. EACH Widget_Instance SHALL maintain independent filter settings
5. EACH Widget_Instance SHALL update independently according to its own Oppdateringsfrekvens
6. WHEN a Widget_Instance is removed from home screen, THE Widget SHALL delete the stored configuration for that instance

