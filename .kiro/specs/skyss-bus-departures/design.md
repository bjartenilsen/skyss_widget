# Design: Skyss Bussavganger Widget

## Overview

Skyss Bussavganger Widget er en Android home screen widget som viser sanntids bussavganger fra Skyss sitt offentlige API. Widgeten gir brukere rask tilgang til avgangsinformasjon uten å måtte åpne en app, med støtte for avansert filtrering, konfigurerbare oppdateringsintervaller og tilpassbare visningsalternativer.

### Hovedfunksjoner

- Sanntidsvisning av bussavganger direkte på home screen
- Søk og velg busstopp ved første konfigurasjon
- Avansert filtrering etter plattform (quay), linjenummer og retning
- Konfigurerbar oppdateringsfrekvens (60-1800 sekunder)
- Manuell oppdatering via refresh-knapp
- Støtte for flere widget-instanser med uavhengige konfigurasjoner
- Mørkt og lyst fargetema
- TERMINAL visningsmodus for avgangsinformasjon
- Automatisk feilhåndtering og offline-støtte

### Teknologivalg

- **Språk**: Kotlin
- **Minimum Android SDK**: API 26 (Android 8.0)
- **Target Android SDK**: API 34 (Android 14)
- **Nettverksbibliotek**: Retrofit 2 med OkHttp
- **JSON-parsing**: Kotlinx Serialization
- **Asynkron behandling**: Kotlin Coroutines
- **Periodiske oppdateringer**: AndroidX WorkManager
- **Datalagring**: SharedPreferences for widget-konfigurasjon
- **UI-komponenter**: RemoteViews for widget-layout

## Architecture

### Overordnet arkitektur

Widgeten følger en lagdelt arkitektur med klar separasjon mellom UI, forretningslogikk og datalag:

```
┌─────────────────────────────────────────────────────────┐
│                    Presentation Layer                    │
│  ┌──────────────────┐         ┌────────────────────┐   │
│  │  AppWidgetProvider│         │ Configuration      │   │
│  │  (Widget UI)      │         │ Activity           │   │
│  └──────────────────┘         └────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                     Business Layer                       │
│  ┌──────────────────┐         ┌────────────────────┐   │
│  │  DepartureService│         │ WidgetUpdateWorker │   │
│  │                  │         │                    │   │
│  └──────────────────┘         └────────────────────┘   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                       Data Layer                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────┐│
│  │  SkyssApiClient  │  │ ConfigRepository │  │ Cache ││
│  │                  │  │                  │  │       ││
│  └──────────────────┘  └──────────────────┘  └───────┘│
└─────────────────────────────────────────────────────────┘
```

### Komponentbeskrivelse

#### Presentation Layer

**SkyssWidgetProvider (AppWidgetProvider)**
- Håndterer widget-livssyklus (onUpdate, onDeleted, onEnabled, onDisabled)
- Bygger RemoteViews for widget-layout
- Registrerer click-handlers for refresh-knapp og widget-tap
- Delegerer datainnhenting til DepartureService

**ConfigurationActivity**
- Presenterer konfigureringsgrensesnitt ved første widget-plassering
- Tillater rekonfigurering av eksisterende widgets
- Håndterer busstopp-søk via Skyss API
- Lagrer widget-konfigurasjon via ConfigRepository
- Validerer brukerinput før lagring

#### Business Layer

**DepartureService**
- Orkestrerer innhenting av avganger fra Skyss API
- Anvender konfigurerte filtre (quay, linje, retning)
- Transformerer API-responser til domeneobjekter
- Håndterer feil og fallback til cachet data
- Implementerer retry-logikk for nettverksfeil

**WidgetUpdateWorker (WorkManager Worker)**
- Periodisk bakgrunnsjobb for automatisk oppdatering
- Respekterer konfigurerbar oppdateringsfrekvens per widget-instans
- Håndterer battery optimization constraints
- Oppdaterer alle aktive widget-instanser

#### Data Layer

**SkyssApiClient**
- Retrofit-basert HTTP-klient for Skyss API
- Implementerer API-endepunkter:
  - Søk etter busstopp
  - Hent avganger for busstopp
- Håndterer autentisering og headers
- Implementerer timeout og retry-policy
- Rate limiting for å respektere API-begrensninger

**ConfigRepository**
- Abstraksjon over SharedPreferences
- CRUD-operasjoner for widget-konfigurasjon
- Serialisering/deserialisering av konfigurasjonsdata
- Håndterer flere widget-instanser

**DepartureCache**
- In-memory cache for siste vellykkede API-respons
- Fallback når nettverkstilgang feiler
- TTL-basert invalidering (5 minutter)

### Dataflyt

#### Widget-oppdatering (automatisk)

```
WorkManager Timer → WidgetUpdateWorker → DepartureService
                                              ↓
                                    SkyssApiClient → Skyss API
                                              ↓
                                    Parse & Filter Departures
                                              ↓
                                    Update Cache
                                              ↓
                                    SkyssWidgetProvider → RemoteViews
                                              ↓
                                    AppWidgetManager → Home Screen
```

#### Widget-oppdatering (manuell)

```
User taps refresh → PendingIntent → SkyssWidgetProvider
                                              ↓
                                    DepartureService → SkyssApiClient
                                              ↓
                                    Update Widget UI
```

#### Widget-konfigurasjon

```
User adds widget → ConfigurationActivity
                          ↓
                   User searches stop → SkyssApiClient
                          ↓
                   User selects stop & filters
                          ↓
                   ConfigRepository.save()
                          ↓
                   Schedule WorkManager job
                          ↓
                   Initial widget update
```

## Components and Interfaces

### Core Components

#### 1. SkyssWidgetProvider

```kotlin
class SkyssWidgetProvider : AppWidgetProvider() {
    override fun onUpdate(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetIds: IntArray
    )
    
    override fun onDeleted(context: Context, appWidgetIds: IntArray)
    
    override fun onEnabled(context: Context)
    
    override fun onDisabled(context: Context)
    
    private fun updateWidget(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetId: Int,
        departures: List<Departure>,
        config: WidgetConfig
    )
    
    private fun buildRemoteViews(
        context: Context,
        appWidgetId: Int,
        departures: List<Departure>,
        config: WidgetConfig
    ): RemoteViews
    
    private fun showLoadingState(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetId: Int
    )
    
    private fun showErrorState(
        context: Context,
        appWidgetManager: AppWidgetManager,
        appWidgetId: Int,
        error: WidgetError
    )
}
```

#### 2. ConfigurationActivity

```kotlin
class ConfigurationActivity : AppCompatActivity() {
    private lateinit var viewModel: ConfigurationViewModel
    private var appWidgetId: Int = AppWidgetManager.INVALID_APPWIDGET_ID
    
    override fun onCreate(savedInstanceState: Bundle?)
    
    private fun setupBusStopSearch()
    
    private fun displaySearchResults(stops: List<BusStop>)
    
    private fun onBusStopSelected(stop: BusStop)
    
    private fun setupFilters()
    
    private fun setupUpdateFrequency()
    
    private fun setupDisplayMode()
    
    private fun setupColorTheme()
    
    private fun saveConfiguration()
    
    private fun finishConfiguration()
}
```

#### 3. DepartureService

```kotlin
interface DepartureService {
    suspend fun getDepartures(
        stopId: String,
        filters: DepartureFilters
    ): Result<List<Departure>>
    
    suspend fun searchBusStops(query: String): Result<List<BusStop>>
}

class DepartureServiceImpl(
    private val apiClient: SkyssApiClient,
    private val cache: DepartureCache
) : DepartureService {
    
    override suspend fun getDepartures(
        stopId: String,
        filters: DepartureFilters
    ): Result<List<Departure>> {
        return try {
            val response = apiClient.getDepartures(
                stopId = stopId,
                quayIds = filters.quayIds,
                lineNumbers = filters.lineNumbers,
                direction = filters.direction,
                timeRange = 60 // minutes
            )
            
            val departures = response.toDepartures()
                .sortedBy { it.departureTime }
                .take(10)
            
            cache.put(stopId, departures)
            Result.success(departures)
        } catch (e: Exception) {
            cache.get(stopId)?.let { cached ->
                Result.success(cached)
            } ?: Result.failure(e)
        }
    }
    
    override suspend fun searchBusStops(query: String): Result<List<BusStop>> {
        return try {
            val response = apiClient.searchStops(query)
            Result.success(response.toBusStops())
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
```

#### 4. SkyssApiClient

```kotlin
interface SkyssApiClient {
    @GET("stop-places")
    suspend fun searchStops(
        @Query("query") query: String
    ): StopPlacesResponse
    
    @GET("stop-places/{stopId}/departures")
    suspend fun getDepartures(
        @Path("stopId") stopId: String,
        @Query("quayIds") quayIds: List<String>?,
        @Query("lineNumbers") lineNumbers: List<String>?,
        @Query("direction") direction: String?,
        @Query("timeRange") timeRange: Int
    ): DeparturesResponse
}

class SkyssApiClientImpl {
    companion object {
        private const val BASE_URL = "https://api.skyss.no/v1/"
        private const val TIMEOUT_SECONDS = 30L
        private const val MAX_RETRIES = 3
    }
    
    private val retrofit: Retrofit = Retrofit.Builder()
        .baseUrl(BASE_URL)
        .client(createOkHttpClient())
        .addConverterFactory(Json.asConverterFactory("application/json".toMediaType()))
        .build()
    
    private fun createOkHttpClient(): OkHttpClient {
        return OkHttpClient.Builder()
            .connectTimeout(TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .readTimeout(TIMEOUT_SECONDS, TimeUnit.SECONDS)
            .addInterceptor(HeaderInterceptor())
            .addInterceptor(RateLimitInterceptor())
            .build()
    }
}
```

#### 5. ConfigRepository

```kotlin
interface ConfigRepository {
    fun saveConfig(appWidgetId: Int, config: WidgetConfig)
    fun getConfig(appWidgetId: Int): WidgetConfig?
    fun deleteConfig(appWidgetId: Int)
    fun getAllConfigs(): Map<Int, WidgetConfig>
}

class ConfigRepositoryImpl(
    private val context: Context
) : ConfigRepository {
    
    private val prefs: SharedPreferences = context.getSharedPreferences(
        "widget_configs",
        Context.MODE_PRIVATE
    )
    
    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
    }
    
    override fun saveConfig(appWidgetId: Int, config: WidgetConfig) {
        val configJson = json.encodeToString(config)
        prefs.edit().putString(appWidgetId.toString(), configJson).apply()
    }
    
    override fun getConfig(appWidgetId: Int): WidgetConfig? {
        val configJson = prefs.getString(appWidgetId.toString(), null) ?: return null
        return try {
            json.decodeFromString(configJson)
        } catch (e: Exception) {
            null
        }
    }
    
    override fun deleteConfig(appWidgetId: Int) {
        prefs.edit().remove(appWidgetId.toString()).apply()
    }
    
    override fun getAllConfigs(): Map<Int, WidgetConfig> {
        return prefs.all.mapNotNull { (key, value) ->
            val widgetId = key.toIntOrNull() ?: return@mapNotNull null
            val config = try {
                json.decodeFromString<WidgetConfig>(value as String)
            } catch (e: Exception) {
                return@mapNotNull null
            }
            widgetId to config
        }.toMap()
    }
}
```

#### 6. WidgetUpdateWorker

```kotlin
class WidgetUpdateWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {
    
    private val departureService: DepartureService = DepartureServiceImpl(
        SkyssApiClientImpl.create(),
        DepartureCache.getInstance()
    )
    
    private val configRepository: ConfigRepository = ConfigRepositoryImpl(context)
    
    override suspend fun doWork(): Result {
        val appWidgetManager = AppWidgetManager.getInstance(applicationContext)
        val configs = configRepository.getAllConfigs()
        
        configs.forEach { (widgetId, config) ->
            try {
                val result = departureService.getDepartures(
                    stopId = config.stopId,
                    filters = config.filters
                )
                
                result.onSuccess { departures ->
                    SkyssWidgetProvider.updateWidget(
                        applicationContext,
                        appWidgetManager,
                        widgetId,
                        departures,
                        config
                    )
                }
            } catch (e: Exception) {
                // Log error but continue with other widgets
            }
        }
        
        return Result.success()
    }
    
    companion object {
        fun schedule(context: Context, widgetId: Int, intervalSeconds: Long) {
            val workRequest = PeriodicWorkRequestBuilder<WidgetUpdateWorker>(
                intervalSeconds,
                TimeUnit.SECONDS
            )
                .setConstraints(
                    Constraints.Builder()
                        .setRequiredNetworkType(NetworkType.CONNECTED)
                        .build()
                )
                .addTag("widget_update_$widgetId")
                .build()
            
            WorkManager.getInstance(context).enqueueUniquePeriodicWork(
                "widget_update_$widgetId",
                ExistingPeriodicWorkPolicy.REPLACE,
                workRequest
            )
        }
        
        fun cancel(context: Context, widgetId: Int) {
            WorkManager.getInstance(context).cancelAllWorkByTag("widget_update_$widgetId")
        }
    }
}
```

## Data Models

### Domain Models

```kotlin
data class Departure(
    val lineNumber: String,
    val destination: String,
    val departureTime: LocalDateTime,
    val isRealTime: Boolean,
    val quayId: String,
    val direction: Direction
)

data class BusStop(
    val id: String,
    val name: String,
    val quays: List<Quay>
)

data class Quay(
    val id: String,
    val name: String,
    val publicCode: String?
)

enum class Direction {
    INBOUND,
    OUTBOUND
}

data class WidgetConfig(
    val stopId: String,
    val stopName: String,
    val filters: DepartureFilters,
    val updateFrequencySeconds: Long = 300,
    val displayMode: DisplayMode = DisplayMode.TERMINAL,
    val colorTheme: ColorTheme = ColorTheme.SYSTEM
)

data class DepartureFilters(
    val quayIds: List<String> = emptyList(),
    val lineNumbers: List<String> = emptyList(),
    val direction: Direction? = null
)

enum class DisplayMode {
    TERMINAL
}

enum class ColorTheme {
    LIGHT,
    DARK,
    SYSTEM
}

sealed class WidgetError {
    object NetworkError : WidgetError()
    object ApiError : WidgetError()
    object NoDepartures : WidgetError()
}
```

### API Response Models

```kotlin
@Serializable
data class StopPlacesResponse(
    val stopPlaces: List<StopPlaceDto>
)

@Serializable
data class StopPlaceDto(
    val id: String,
    val name: String,
    val quays: List<QuayDto>
)

@Serializable
data class QuayDto(
    val id: String,
    val name: String,
    val publicCode: String?
)

@Serializable
data class DeparturesResponse(
    val departures: List<DepartureDto>
)

@Serializable
data class DepartureDto(
    val lineNumber: String,
    val destinationDisplay: DestinationDisplayDto,
    val expectedDepartureTime: String?,
    val aimedDepartureTime: String,
    val quayId: String,
    val directionType: String
)

@Serializable
data class DestinationDisplayDto(
    val frontText: String
)
```

### Mapping Extensions

```kotlin
fun StopPlacesResponse.toBusStops(): List<BusStop> {
    return stopPlaces.map { it.toBusStop() }
}

fun StopPlaceDto.toBusStop(): BusStop {
    return BusStop(
        id = id,
        name = name,
        quays = quays.map { it.toQuay() }
    )
}

fun QuayDto.toQuay(): Quay {
    return Quay(
        id = id,
        name = name,
        publicCode = publicCode
    )
}

fun DeparturesResponse.toDepartures(): List<Departure> {
    return departures.map { it.toDeparture() }
}

fun DepartureDto.toDeparture(): Departure {
    val departureTime = expectedDepartureTime?.let {
        LocalDateTime.parse(it, DateTimeFormatter.ISO_DATE_TIME)
    } ?: LocalDateTime.parse(aimedDepartureTime, DateTimeFormatter.ISO_DATE_TIME)
    
    return Departure(
        lineNumber = lineNumber,
        destination = destinationDisplay.frontText,
        departureTime = departureTime,
        isRealTime = expectedDepartureTime != null,
        quayId = quayId,
        direction = when (directionType.lowercase()) {
            "inbound" -> Direction.INBOUND
            "outbound" -> Direction.OUTBOUND
            else -> Direction.OUTBOUND
        }
    )
}
```


### Widget Layout

#### RemoteViews Structure

```xml
<!-- widget_layout.xml -->
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="8dp"
    android:background="@drawable/widget_background">
    
    <!-- Header -->
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        
        <TextView
            android:id="@+id/stop_name"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:textSize="16sp"
            android:textStyle="bold" />
        
        <ImageButton
            android:id="@+id/refresh_button"
            android:layout_width="32dp"
            android:layout_height="32dp"
            android:src="@drawable/ic_refresh"
            android:background="?attr/selectableItemBackgroundBorderless" />
    </LinearLayout>
    
    <!-- Departures List -->
    <ListView
        android:id="@+id/departures_list"
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1" />
    
    <!-- Status Text (for errors/empty state) -->
    <TextView
        android:id="@+id/status_text"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:visibility="gone" />
</LinearLayout>
```

```xml
<!-- departure_item.xml -->
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="4dp">
    
    <TextView
        android:id="@+id/line_number"
        android:layout_width="48dp"
        android:layout_height="wrap_content"
        android:textSize="18sp"
        android:textStyle="bold"
        android:gravity="center" />
    
    <TextView
        android:id="@+id/destination"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:textSize="14sp"
        android:ellipsize="end"
        android:maxLines="1" />
    
    <TextView
        android:id="@+id/departure_time"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="14sp"
        android:textStyle="bold" />
</LinearLayout>
```

