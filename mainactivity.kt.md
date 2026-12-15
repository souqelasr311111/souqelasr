```kotlin
package com.souqelasr.app

import android.content.Context
import android.net.Uri
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.animation.EnterTransition
import androidx.compose.animation.ExitTransition
import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.heightIn
import androidx.compose.foundation.layout.navigationBarsPadding
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.width
import androidx.compose.foundation.layout.widthIn
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.automirrored.filled.Send
import androidx.compose.material.icons.filled.Close
import androidx.compose.material.icons.filled.SmartToy
import androidx.compose.material.icons.filled.SupportAgent
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.Icon
import androidx.compose.material3.IconButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.OutlinedTextFieldDefaults
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalLayoutDirection
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.LayoutDirection
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.window.Dialog
import androidx.compose.ui.window.DialogProperties
import androidx.core.content.edit
import androidx.navigation.NavHostController
import androidx.navigation.NavType
import androidx.navigation.compose.NavHost
import androidx.navigation.compose.composable
import androidx.navigation.compose.currentBackStackEntryAsState
import androidx.navigation.compose.rememberNavController
import androidx.navigation.navArgument
import coil.Coil
import coil.ImageLoader
import coil.disk.DiskCache
import coil.memory.MemoryCache
import io.github.jan.supabase.postgrest.postgrest
import io.github.jan.supabase.postgrest.query.Columns
import io.github.jan.supabase.postgrest.query.Order
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.async
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import kotlinx.serialization.json.Json
import kotlinx.serialization.json.JsonArray
import kotlinx.serialization.json.JsonObject
import kotlinx.serialization.json.JsonPrimitive
import kotlinx.serialization.json.booleanOrNull
import kotlinx.serialization.json.buildJsonObject
import kotlinx.serialization.json.contentOrNull
import kotlinx.serialization.json.doubleOrNull
import kotlinx.serialization.json.intOrNull
import kotlinx.serialization.json.jsonArray
import kotlinx.serialization.json.jsonObject
import kotlinx.serialization.json.put
import java.text.NumberFormat
import java.util.Locale
import kotlin.time.Duration.Companion.milliseconds

data class StoreCartItem(
    val id: String,
    val type: String = "منتج",
    val name: String = "",
    val price: Double = 0.0,
    val img: String = "",
    val qty: Int = 1
)

data class StoreFavItem(
    val id: String,
    val type: String = "منتج",
    val name: String = "",
    val price: Double = 0.0,
    val img: String = ""
)

object SouqStore {
    val cartItems = mutableStateListOf<StoreCartItem>()
    val favoriteItems = mutableStateListOf<StoreFavItem>()
    private var initialized = false

    fun init(context: Context) {
        if (initialized) return
        initialized = true
        val prefs = context.getSharedPreferences("souq_elasr_prefs", Context.MODE_PRIVATE)

        try {
            val rawCart = prefs.getString("souq_elasr_cart", "[]") ?: "[]"
            val arr = Json.parseToJsonElement(rawCart).jsonArray
            cartItems.clear()
            arr.forEach { el ->
                val o = el.jsonObject
                val id = (o["id"] as? JsonPrimitive)?.contentOrNull ?: ""
                if (id.isNotBlank()) {
                    cartItems.add(
                        StoreCartItem(
                            id = id,
                            type = (o["type"] as? JsonPrimitive)?.contentOrNull ?: "منتج",
                            name = (o["name"] as? JsonPrimitive)?.contentOrNull ?: "",
                            price = (o["price"] as? JsonPrimitive)?.doubleOrNull
                                ?: (o["price"] as? JsonPrimitive)?.contentOrNull?.toDoubleOrNull()
                                ?: 0.0,
                            img = (o["img"] as? JsonPrimitive)?.contentOrNull ?: "",
                            qty = ((o["qty"] as? JsonPrimitive)?.intOrNull ?: 1).coerceAtLeast(1)
                        )
                    )
                }
            }
        } catch (_: Throwable) {
        }

        try {
            val rawFav = prefs.getString("souq_elasr_favorites", "{}") ?: "{}"
            val obj = Json.parseToJsonElement(rawFav).jsonObject
            favoriteItems.clear()
            obj.entries.forEach { (k, v) ->
                when (v) {
                    is JsonPrimitive -> {
                        val active = v.booleanOrNull ?: (v.contentOrNull == "true")
                        if (active && k.isNotBlank()) {
                            favoriteItems.add(StoreFavItem(id = k))
                        }
                    }
                    is JsonObject -> {
                        val id = (v["id"] as? JsonPrimitive)?.contentOrNull ?: k
                        if (id.isNotBlank()) {
                            favoriteItems.add(
                                StoreFavItem(
                                    id = id,
                                    type = (v["type"] as? JsonPrimitive)?.contentOrNull ?: "منتج",
                                    name = (v["name"] as? JsonPrimitive)?.contentOrNull ?: "",
                                    price = (v["price"] as? JsonPrimitive)?.doubleOrNull
                                        ?: (v["price"] as? JsonPrimitive)?.contentOrNull?.toDoubleOrNull()
                                        ?: 0.0,
                                    img = (v["img"] as? JsonPrimitive)?.contentOrNull ?: ""
                                )
                            )
                        }
                    }
                    else -> {}
                }
            }
        } catch (_: Throwable) {
        }
    }

    private fun saveCart(context: Context) {
        try {
            val prefs = context.getSharedPreferences("souq_elasr_prefs", Context.MODE_PRIVATE)
            val arr = JsonArray(
                cartItems.map { item ->
                    buildJsonObject {
                        put("id", item.id)
                        put("type", item.type)
                        put("name", item.name)
                        put("price", item.price)
                        put("img", item.img)
                        put("qty", item.qty)
                    }
                }
            )
            prefs.edit { putString("souq_elasr_cart", arr.toString()) }
        } catch (_: Throwable) {
        }
    }

    private fun saveFavorites(context: Context) {
        try {
            val prefs = context.getSharedPreferences("souq_elasr_prefs", Context.MODE_PRIVATE)
            val obj = buildJsonObject {
                favoriteItems.forEach { item ->
                    put(
                        item.id,
                        buildJsonObject {
                            put("id", item.id)
                            put("type", item.type)
                            put("name", item.name)
                            put("price", item.price)
                            put("img", item.img)
                        }
                    )
                }
            }
            prefs.edit { putString("souq_elasr_favorites", obj.toString()) }
        } catch (_: Throwable) {
        }
    }

    fun totalCartCount(): Int = cartItems.sumOf { it.qty.coerceAtLeast(1) }

    @Suppress("unused")
    fun cartQtyFor(id: String): Int = cartItems.firstOrNull { it.id == id }?.qty ?: 0

    fun addToCart(
        context: Context,
        id: String,
        type: String,
        name: String,
        price: Double,
        img: String
    ) {
        val idx = cartItems.indexOfFirst { it.id == id }
        if (idx >= 0) {
            val old = cartItems[idx]
            cartItems[idx] = old.copy(
                qty = old.qty + 1,
                name = name.ifBlank { old.name },
                price = if (price > 0.0) price else old.price,
                img = img.ifBlank { old.img }
            )
        } else {
            cartItems.add(
                StoreCartItem(
                    id = id,
                    type = type.ifBlank { "منتج" },
                    name = name,
                    price = price,
                    img = img,
                    qty = 1
                )
            )
        }
        saveCart(context)
    }

    fun updateCartQty(context: Context, id: String, delta: Int) {
        val idx = cartItems.indexOfFirst { it.id == id }
        if (idx < 0) return
        val old = cartItems[idx]
        val nextQty = old.qty + delta
        if (nextQty <= 0) {
            cartItems.removeAt(idx)
        } else {
            cartItems[idx] = old.copy(qty = nextQty)
        }
        saveCart(context)
    }

    fun removeFromCart(context: Context, id: String) {
        cartItems.removeAll { it.id == id }
        saveCart(context)
    }

    fun clearCart(context: Context) {
        cartItems.clear()
        saveCart(context)
    }

    @Suppress("unused")
    fun updateCartItemDetails(
        context: Context,
        id: String,
        type: String,
        name: String,
        price: Double,
        img: String
    ) {
        val idx = cartItems.indexOfFirst { it.id == id }
        if (idx < 0) return
        val old = cartItems[idx]
        cartItems[idx] = old.copy(
            type = type.ifBlank { old.type },
            name = name.ifBlank { old.name },
            price = if (price > 0.0) price else old.price,
            img = img.ifBlank { old.img }
        )
        saveCart(context)
    }

    fun isFavorite(id: String): Boolean = favoriteItems.any { it.id == id }

    fun toggleFavorite(
        context: Context,
        id: String,
        type: String,
        name: String,
        price: Double,
        img: String
    ) {
        val idx = favoriteItems.indexOfFirst { it.id == id }
        if (idx >= 0) {
            favoriteItems.removeAt(idx)
        } else {
            favoriteItems.add(
                StoreFavItem(
                    id = id,
                    type = type.ifBlank { "منتج" },
                    name = name,
                    price = price,
                    img = img
                )
            )
        }
        saveFavorites(context)
    }

    fun removeFavorite(context: Context, id: String) {
        favoriteItems.removeAll { it.id == id }
        saveFavorites(context)
    }

    @Suppress("unused")
    fun updateFavoriteDetails(
        context: Context,
        id: String,
        type: String,
        name: String,
        price: Double,
        img: String
    ) {
        val idx = favoriteItems.indexOfFirst { it.id == id }
        if (idx < 0) return
        val old = favoriteItems[idx]
        favoriteItems[idx] = old.copy(
            type = type.ifBlank { old.type },
            name = name.ifBlank { old.name },
            price = if (price > 0.0) price else old.price,
            img = img.ifBlank { old.img }
        )
        saveFavorites(context)
    }
}

object SouqCatalogCache {
    private const val TTL_MS = 300_000L // 5 minutes
    var homeSnapshot: Any? = null
    var homeFetchedAtMs: Long = 0L

    var catalogItems: List<CatalogItem>? = null
    var catalogFetchedAtMs: Long = 0L

    fun isHomeFresh(): Boolean =
        homeSnapshot != null && (System.currentTimeMillis() - homeFetchedAtMs) < TTL_MS

    fun isCatalogFresh(): Boolean =
        catalogItems != null && (System.currentTimeMillis() - catalogFetchedAtMs) < TTL_MS

    fun invalidate() {
        homeSnapshot = null
        homeFetchedAtMs = 0L
        catalogItems = null
        catalogFetchedAtMs = 0L
    }
}

@Composable
fun BrandLaunchSplashScreen(onTimeout: () -> Unit) {
    LaunchedEffect(Unit) {
        delay(250.milliseconds)
        onTimeout()
    }
    Box(
        modifier = Modifier
            .fillMaxSize()
            .background(Color(0xFF0B0C10)),
        contentAlignment = Alignment.Center
    ) {
        Column(
            modifier = Modifier
                .fillMaxWidth()
                .padding(horizontal = 16.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Image(
                painter = painterResource(id = R.drawable.souq_splash_logo),
                contentDescription = "Souq El-Asr Logo",
                modifier = Modifier.fillMaxWidth(),
                contentScale = ContentScale.FillWidth
            )
            Spacer(modifier = Modifier.height(20.dp))
            Text(
                text = "مع سوق العصر انت دايما مميز ⭐ 😉",
                color = Color(0xFFD4AF37),
                fontSize = 20.sp,
                fontWeight = FontWeight.Bold,
                textAlign = TextAlign.Center
            )
        }
    }
}

private data class AiCatalogItem(
    val id: String,
    val type: String,
    val name: String,
    val category: String,
    val brand: String,
    val model: String,
    val price: Double,
    val extra: String
)

private object AiCatalogMemoryCache {
    private const val TTL_MS = 300_000L
    var items: List<AiCatalogItem> = emptyList()
    var fetchedAtMs: Long = 0L

    fun isFresh(): Boolean =
        items.isNotEmpty() && (System.currentTimeMillis() - fetchedAtMs) < TTL_MS
}

private data class AiChatMessage(
    val isUser: Boolean,
    val text: String,
    val showLiveSupport: Boolean = false,
    val matchedItems: List<AiCatalogItem> = emptyList()
)

private fun aiStr(obj: JsonObject?, key: String): String {
    if (obj == null) return ""
    return (obj[key] as? JsonPrimitive)?.contentOrNull?.trim() ?: ""
}

private fun aiPrice(obj: JsonObject?): Double {
    if (obj == null) return 0.0
    val prim = obj["price"] as? JsonPrimitive ?: return 0.0
    return prim.doubleOrNull ?: prim.contentOrNull?.toDoubleOrNull() ?: 0.0
}

private fun aiIsHidden(obj: JsonObject?): Boolean {
    if (obj == null) return false
    return (obj["is_hidden"] as? JsonPrimitive)?.booleanOrNull ?: false
}

private fun aiNormalize(s: String): String {
    return s.lowercase()
        .replace('أ', 'ا')
        .replace('إ', 'ا')
        .replace('آ', 'ا')
        .replace('ة', 'ه')
        .replace('ى', 'ي')
        .trim()
}

private fun aiWantsHumanSupport(q: String): Boolean {
    val n = aiNormalize(q)
    val triggers = listOf(
        "حد حقيقي", "خدمه العملاء", "موظف", "بني ادم", "بشري",
        "لايف شات", "اكلم حد", "عايز اكلم", "محتاج حد",
        "support", "human", "live chat", "agent"
    )
    return triggers.any { n.contains(it) }
}

private fun aiFormatPrice(price: Double): String {
    return NumberFormat.getNumberInstance(Locale.US).format(price.toLong()) + " ج.م"
}

@Composable
fun SouqAiChatOverlay(
    isDark: Boolean,
    isArabic: Boolean,
    onNavigateToSupport: () -> Unit,
    onNavigateToProductDetail: (id: String, type: String) -> Unit
) {
    val scope = rememberCoroutineScope()
    var isOpen by remember { mutableStateOf(false) }
    var loadedHistory by remember { mutableStateOf(false) }
    var isSending by remember { mutableStateOf(false) }
    var inputText by remember { mutableStateOf("") }
    val messages = remember { mutableStateListOf<AiChatMessage>() }
    val scrollState = rememberScrollState()

    val surfaceColor = if (isDark) Color(0xFF0B0B0F) else Color(0xFFFFFFFF)
    val containerColor = if (isDark) Color(0xFF16161D) else Color(0xFFF5F7FF)
    val primaryColor = if (isDark) Color(0xFFD4AF37) else Color(0xFF075BFF)
    val onPrimaryColor = if (isDark) Color(0xFF0B0B0F) else Color(0xFFFFFFFF)
    val onSurfaceColor = if (isDark) Color(0xFFFFFFFF) else Color(0xFF061B55)
    val mutedColor = if (isDark) Color(0xFFA8A8B3) else Color(0xFF64748B)
    val outlineColor = if (isDark) Color(0xFF2A2A35) else Color(0xFFDCE6FF)

    LaunchedEffect(isOpen) {
        if (isOpen && !loadedHistory) {
            loadedHistory = true
            try {
                val loaded = withContext(Dispatchers.IO) {
                    val raw = SupabaseModule.client.postgrest["ai_chats"]
                        .select(Columns.list("id", "question", "answer", "created_at")) {
                            order("created_at", Order.ASCENDING)
                            limit(30)
                        }
                        .data
                    Json.parseToJsonElement(raw).jsonArray.filterIsInstance<JsonObject>()
                }
                messages.clear()
                if (loaded.isNotEmpty()) {
                    loaded.forEach { row ->
                        val q = aiStr(row, "question")
                        val a = aiStr(row, "answer")
                        if (q.isNotBlank()) {
                            messages.add(AiChatMessage(isUser = true, text = q))
                        }
                        if (a.isNotBlank()) {
                            messages.add(
                                AiChatMessage(
                                    isUser = false,
                                    text = a,
                                    showLiveSupport = aiWantsHumanSupport(q)
                                )
                            )
                        }
                    }
                } else {
                    messages.add(
                        AiChatMessage(
                            isUser = false,
                            text = if (isArabic) {
                                "أهلاً بك في سوق العصر! اسألني عن أي منتج أو إكسسوار وهرد عليك بالأسعار الحقيقية من المتجر."
                            } else {
                                "Welcome to Souq El-Asr! Ask me about any product or accessory for real store prices."
                            }
                        )
                    )
                }
            } catch (_: Throwable) {
                if (messages.isEmpty()) {
                    messages.add(
                        AiChatMessage(
                            isUser = false,
                            text = if (isArabic) {
                                "أهلاً بك في سوق العصر! اسألني عن أي منتج أو إكسسوار."
                            } else {
                                "Welcome to Souq El-Asr! Ask me about any product or accessory."
                            }
                        )
                    )
                }
            }
        }
    }

    LaunchedEffect(messages.size, isOpen) {
        if (isOpen && messages.isNotEmpty()) {
            delay(60.milliseconds)
            scrollState.animateScrollTo(scrollState.maxValue)
        }
    }

    suspend fun generateRealAiReply(question: String): AiChatMessage {
        if (aiWantsHumanSupport(question)) {
            return AiChatMessage(
                isUser = false,
                text = if (isArabic) {
                    "أكيد! تقدر تتواصل مباشرة مع خدمة العملاء في اللايف شات من الزرار ده:"
                } else {
                    "Sure! You can talk directly with customer support in Live Chat here:"
                },
                showLiveSupport = true
            )
        }

        return try {
            val catalog = if (AiCatalogMemoryCache.isFresh()) {
                AiCatalogMemoryCache.items
            } else {
                withContext(Dispatchers.IO) {
                    coroutineScope {
                        val prodDeferred = async {
                            val raw = SupabaseModule.client.postgrest["products"]
                                .select(
                                    Columns.list(
                                        "id", "full_name", "category", "company",
                                        "model", "price", "ram", "storage", "features", "is_hidden"
                                    )
                                )
                                .data
                            Json.parseToJsonElement(raw).jsonArray.filterIsInstance<JsonObject>()
                        }
                        val accDeferred = async {
                            val raw = SupabaseModule.client.postgrest["accessories"]
                                .select(
                                    Columns.list(
                                        "id", "full_name", "category", "brand", "model", "price", "specs"
                                    )
                                ) {
                                    order("id", Order.ASCENDING)
                                }
                                .data
                            Json.parseToJsonElement(raw).jsonArray.filterIsInstance<JsonObject>()
                        }

                        val prodRows = runCatching { prodDeferred.await() }.getOrDefault(emptyList())
                        val accRows = runCatching { accDeferred.await() }.getOrDefault(emptyList())

                        val list = mutableListOf<AiCatalogItem>()
                        prodRows.forEach { r ->
                            if (!aiIsHidden(r)) {
                                val id = aiStr(r, "id")
                                if (id.isNotBlank()) {
                                    val ram = aiStr(r, "ram")
                                    val storage = aiStr(r, "storage")
                                    val features = aiStr(r, "features")
                                    val extra = listOfNotNull(
                                        if (ram.isNotBlank()) "رام $ram" else null,
                                        if (storage.isNotBlank()) "تخزين $storage" else null,
                                        features.ifBlank { null }
                                    ).joinToString(" • ")
                                    list.add(
                                        AiCatalogItem(
                                            id = id,
                                            type = "منتج",
                                            name = aiStr(r, "full_name"),
                                            category = aiStr(r, "category"),
                                            brand = aiStr(r, "company"),
                                            model = aiStr(r, "model"),
                                            price = aiPrice(r),
                                            extra = extra
                                        )
                                    )
                                }
                            }
                        }
                        accRows.forEach { r ->
                            val id = aiStr(r, "id")
                            if (id.isNotBlank()) {
                                list.add(
                                    AiCatalogItem(
                                        id = id,
                                        type = "اكسسوار",
                                        name = aiStr(r, "full_name"),
                                        category = aiStr(r, "category").ifBlank { "اكسسوارات" },
                                        brand = aiStr(r, "brand"),
                                        model = aiStr(r, "model"),
                                        price = aiPrice(r),
                                        extra = aiStr(r, "specs")
                                    )
                                )
                            }
                        }
                        AiCatalogMemoryCache.items = list
                        AiCatalogMemoryCache.fetchedAtMs = System.currentTimeMillis()
                        list
                    }
                }
            }

            if (catalog.isEmpty()) {
                return AiChatMessage(
                    isUser = false,
                    text = if (isArabic) {
                        "المتجر فاضي حالياً ومفيش منتجات مسجلة في قاعدة البيانات."
                    } else {
                        "The store has no products registered right now."
                    }
                )
            }

            val normQ = aiNormalize(question)

            val greetings = listOf("اهلا", "مرحبا", "السلام عليكم", "صباح", "مساء", "ازيك", "عامل ايه", "hello", "hi", "hey")
            if (greetings.any { normQ == it || normQ.startsWith("$it ") } && normQ.split(" ").size <= 4) {
                return AiChatMessage(
                    isUser = false,
                    text = if (isArabic) {
                        "أهلاً بك في سوق العصر! مع سوق العصر انت دايما مميز. قولي بتدور على إيه (موبايل، لابتوب، تابلت، سماعة، أو ميزانيتك كام) وهجيبلك أنسب الاختيارات فوراً."
                    } else {
                        "Welcome to Souq El-Asr! Tell me what device or budget you're looking for and I'll find the best options."
                    }
                )
            }

            if (normQ.contains("ضمان") || normQ.contains("استرجاع") || normQ.contains("استبدال") || normQ.contains("سياسه")) {
                return AiChatMessage(
                    isUser = false,
                    text = if (isArabic) {
                        "جميع الأجهزة الجديدة بضمان الوكيل الرسمي، والمستعمل وفتح الكرتونة مفحوصين بالكامل بضمان المحل، مع إمكانية الاستبدال والاسترجاع خلال 14 يوم حسب حالة الجهاز."
                    } else {
                        "All new devices include official warranty, and used/open-box devices are fully inspected with a 14-day return/exchange policy."
                    }
                )
            }

            if (normQ.contains("فرع") || normQ.contains("فروع") || normQ.contains("عنوان") || normQ.contains("مكان") || normQ.contains("مواعيد")) {
                return AiChatMessage(
                    isUser = false,
                    text = if (isArabic) {
                        "فروعنا متاحة يومياً وتقدر تشوف العناوين وأرقام التليفون وخرائط الوصول مباشرة من صفحة الفروع في التطبيق."
                    } else {
                        "Check our Branches screen for exact store addresses, phone numbers, and working hours."
                    }
                )
            }

            val budgetRegex = Regex("""(\d+(?:\.\d+)?)\s*(الف|الاف|k|جنيه|ج\.م)?""")
            var maxBudget: Double? = null
            val budgetMatch = budgetRegex.find(normQ)
            if (budgetMatch != null && (normQ.contains("تحت") || normQ.contains("اقل") || normQ.contains("حدود") || normQ.contains("ميزان") || normQ.contains("ب") || budgetMatch.groupValues[2].isNotBlank())) {
                val num = budgetMatch.groupValues[1].toDoubleOrNull() ?: 0.0
                val unit = budgetMatch.groupValues[2]
                maxBudget = if (unit.contains("الف") || unit == "k" || (num in 1.0..150.0 && normQ.contains("الف"))) num * 1000.0 else num
            }

            val wantsMobile = normQ.contains("موبايل") || normQ.contains("تليفون") || normQ.contains("فون") || normQ.contains("ايفون") || normQ.contains("سامسونج") || normQ.contains("شاومي") || normQ.contains("اوبو") || normQ.contains("ريلمي")
            val wantsLaptop = normQ.contains("لابتوب") || normQ.contains("لاب") || normQ.contains("laptop")
            val wantsTablet = normQ.contains("تابلت") || normQ.contains("ايباد") || normQ.contains("tablet") || normQ.contains("ipad")
            val wantsAccessory = normQ.contains("سماع") || normQ.contains("ايربودز") || normQ.contains("باور") || normQ.contains("شاحن") || normQ.contains("كابل") || normQ.contains("اكسسوار")
            val wantsCheapest = normQ.contains("ارخص") || normQ.contains("اقتصادي") || normQ.contains("رخيص")

            val stopWords = setOf(
                "عايز", "ابحث", "عن", "سعر", "بكام", "كام", "عندكم", "موجود", "تحت", "اقل", "حدود", "ميزانية", "جنيه", "الف", "الاف",
                "فيه", "هل", "ممكن", "ايه", "في", "من", "على", "لو", "سمحت", "ارخص", "احسن", "افضل", "ترشحلي", "رشحلي", "محتاج"
            )
            val tokens = normQ
                .split(Regex("[\\s\\-_/•,؟?]+"))
                .filter { it.length > 1 && it !in stopWords && !it.all { ch -> ch.isDigit() } }

            val categoryPool = catalog.filter { item ->
                val catHay = aiNormalize("${item.category} ${item.name}")
                val catOk = when {
                    wantsLaptop -> catHay.contains("لابتوب") || catHay.contains("laptop")
                    wantsTablet -> catHay.contains("تابلت") || catHay.contains("tablet") || catHay.contains("ipad")
                    wantsAccessory -> catHay.contains("اكسسوار") || catHay.contains("سماع") || catHay.contains("ايربودز") || catHay.contains("باور") || catHay.contains("شاحن") || catHay.contains("كابل")
                    wantsMobile -> !catHay.contains("لابتوب") && !catHay.contains("تابلت") && !catHay.contains("اكسسوار")
                    else -> true
                }
                val budgetOk = maxBudget == null || item.price <= maxBudget
                catOk && budgetOk
            }

            val searchPool = categoryPool.ifEmpty { catalog }
            val scored = searchPool.map { item ->
                val hay = aiNormalize(
                    listOf(item.name, item.category, item.brand, item.model, item.extra).joinToString(" ")
                )
                var score = 0
                tokens.forEach { tk ->
                    if (hay.contains(tk)) score += 2
                }
                item to score
            }

            val exactMatches = when {
                (wantsCheapest || maxBudget != null) && categoryPool.isNotEmpty() -> {
                    val sortedPool = if (wantsCheapest) categoryPool.sortedBy { it.price } else categoryPool.sortedByDescending { it.price }
                    sortedPool.take(5)
                }
                tokens.isNotEmpty() -> {
                    val threshold = minOf(2, tokens.size * 2)
                    scored.filter { it.second >= threshold }
                        .sortedByDescending { it.second }
                        .take(5)
                        .map { it.first }
                }
                else -> emptyList()
            }

            if (exactMatches.isNotEmpty()) {
                val header = when {
                    maxBudget != null && isArabic -> "دي أنسب الأجهزة المتوفرة في حدود ${aiFormatPrice(maxBudget)}:"
                    wantsCheapest && isArabic -> "دي أرخص الاختيارات المتوفرة حالياً:"
                    isArabic -> "المنتجات المتوفرة حالياً في سوق العصر:"
                    else -> "Available products in Souq El-Asr:"
                }
                val lines = mutableListOf(header)
                exactMatches.forEachIndexed { idx, m ->
                    lines.add("${idx + 1}. ${m.name} (${m.category}) — السعر: ${aiFormatPrice(m.price)}")
                }
                AiChatMessage(
                    isUser = false,
                    text = lines.joinToString("\n"),
                    matchedItems = exactMatches
                )
            } else {
                val partial = scored.filter { it.second > 0 }
                    .sortedByDescending { it.second }
                    .take(3)
                    .map { it.first }
                val suggestions = partial.ifEmpty { catalog.take(3) }
                val sugLines = mutableListOf(
                    if (isArabic) {
                        "ملقيتش نفس الطلب بالظبط، بس دي أقرب حاجات متوفرة عندنا حالياً:"
                    } else {
                        "That exact item isn't available right now, here are the closest matches:"
                    }
                )
                suggestions.forEachIndexed { idx, s ->
                    sugLines.add("${idx + 1}. ${s.name} (${s.category}) — السعر: ${aiFormatPrice(s.price)}")
                }
                AiChatMessage(
                    isUser = false,
                    text = sugLines.joinToString("\n"),
                    matchedItems = suggestions
                )
            }
        } catch (_: Throwable) {
            AiChatMessage(
                isUser = false,
                text = if (isArabic) "مش قادر اوصل لقاعدة البيانات حالياً." else "Unable to reach the database right now."
            )
        }
    }

    fun sendQuestion() {
        val q = inputText.trim()
        if (q.isEmpty() || isSending) return
        inputText = ""
        messages.add(AiChatMessage(isUser = true, text = q))
        scope.launch {
            isSending = true
            try {
                val reply = generateRealAiReply(q)
                messages.add(reply)
                withContext(Dispatchers.IO) {
                    runCatching {
                        val payload = buildJsonObject {
                            put("question", q)
                            put("answer", reply.text)
                        }
                        SupabaseModule.client.postgrest["ai_chats"].insert(payload)
                    }
                }
            } finally {
                isSending = false
            }
        }
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .navigationBarsPadding()
            .padding(end = 16.dp, bottom = 84.dp),
        contentAlignment = Alignment.BottomEnd
    ) {
        FloatingActionButton(
            onClick = { isOpen = true },
            shape = CircleShape,
            containerColor = primaryColor,
            contentColor = onPrimaryColor,
            modifier = Modifier.size(56.dp)
        ) {
            Icon(
                imageVector = Icons.Filled.SmartToy,
                contentDescription = if (isArabic) "مساعد سوق العصر الذكي" else "Souq El-Asr AI Assistant",
                modifier = Modifier.size(26.dp)
            )
        }
    }

    if (isOpen) {
        Dialog(
            onDismissRequest = { isOpen = false },
            properties = DialogProperties(usePlatformDefaultWidth = false)
        ) {
            Surface(
                modifier = Modifier
                    .fillMaxWidth(0.94f)
                    .heightIn(min = 380.dp, max = 580.dp),
                shape = RoundedCornerShape(20.dp),
                color = surfaceColor,
                tonalElevation = 8.dp
            ) {
                Column(modifier = Modifier.fillMaxWidth()) {
                    Row(
                        modifier = Modifier
                            .fillMaxWidth()
                            .background(containerColor)
                            .padding(horizontal = 16.dp, vertical = 12.dp),
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.SpaceBetween
                    ) {
                        Row(
                            verticalAlignment = Alignment.CenterVertically,
                            horizontalArrangement = Arrangement.spacedBy(8.dp)
                        ) {
                            Box(
                                modifier = Modifier
                                    .size(36.dp)
                                    .clip(CircleShape)
                                    .background(primaryColor.copy(alpha = 0.16f)),
                                contentAlignment = Alignment.Center
                            ) {
                                Icon(
                                    imageVector = Icons.Filled.SmartToy,
                                    contentDescription = null,
                                    tint = primaryColor,
                                    modifier = Modifier.size(20.dp)
                                )
                            }
                            Column {
                                Text(
                                    text = if (isArabic) "مساعد سوق العصر الذكي AI" else "Souq El-Asr AI Assistant",
                                    color = onSurfaceColor,
                                    fontWeight = FontWeight.Bold,
                                    fontSize = 15.sp
                                )
                                Text(
                                    text = if (isArabic) "اسأل عن الأسعار والمواصفات" else "Ask about real prices & specs",
                                    color = mutedColor,
                                    fontSize = 11.sp
                                )
                            }
                        }
                        IconButton(onClick = { isOpen = false }) {
                            Icon(
                                imageVector = Icons.Filled.Close,
                                contentDescription = if (isArabic) "إغلاق" else "Close",
                                tint = onSurfaceColor
                            )
                        }
                    }

                    Column(
                        modifier = Modifier
                            .weight(1f, fill = false)
                            .fillMaxWidth()
                            .verticalScroll(scrollState)
                            .padding(14.dp),
                        verticalArrangement = Arrangement.spacedBy(10.dp)
                    ) {
                        messages.forEach { msg ->
                            Row(
                                modifier = Modifier.fillMaxWidth(),
                                horizontalArrangement = if (msg.isUser) Arrangement.End else Arrangement.Start
                            ) {
                                Column(
                                    modifier = Modifier
                                        .widthIn(max = 280.dp)
                                        .clip(RoundedCornerShape(14.dp))
                                        .background(if (msg.isUser) primaryColor else containerColor)
                                        .then(
                                            if (!msg.isUser) Modifier.border(1.dp, outlineColor, RoundedCornerShape(14.dp))
                                            else Modifier
                                        )
                                        .padding(12.dp),
                                    verticalArrangement = Arrangement.spacedBy(8.dp)
                                ) {
                                    Text(
                                        text = msg.text,
                                        color = if (msg.isUser) onPrimaryColor else onSurfaceColor,
                                        fontSize = 13.sp,
                                        lineHeight = 20.sp
                                    )

                                    if (msg.matchedItems.isNotEmpty()) {
                                        Column(verticalArrangement = Arrangement.spacedBy(6.dp)) {
                                            msg.matchedItems.forEach { item ->
                                                Row(
                                                    modifier = Modifier
                                                        .fillMaxWidth()
                                                        .clip(RoundedCornerShape(10.dp))
                                                        .background(surfaceColor)
                                                        .border(1.dp, outlineColor, RoundedCornerShape(10.dp))
                                                        .clickable {
                                                            isOpen = false
                                                            onNavigateToProductDetail(item.id, item.type)
                                                        }
                                                        .padding(horizontal = 10.dp, vertical = 8.dp),
                                                    horizontalArrangement = Arrangement.SpaceBetween,
                                                    verticalAlignment = Alignment.CenterVertically
                                                ) {
                                                    Text(
                                                        text = item.name,
                                                        color = onSurfaceColor,
                                                        fontSize = 12.sp,
                                                        fontWeight = FontWeight.SemiBold,
                                                        maxLines = 1,
                                                        overflow = TextOverflow.Ellipsis,
                                                        modifier = Modifier.weight(1f)
                                                    )
                                                    Spacer(modifier = Modifier.width(8.dp))
                                                    Text(
                                                        text = aiFormatPrice(item.price),
                                                        color = primaryColor,
                                                        fontSize = 12.sp,
                                                        fontWeight = FontWeight.Bold
                                                    )
                                                }
                                            }
                                        }
                                    }

                                    if (msg.showLiveSupport) {
                                        Button(
                                            onClick = {
                                                isOpen = false
                                                onNavigateToSupport()
                                            },
                                            shape = CircleShape,
                                            colors = ButtonDefaults.buttonColors(
                                                containerColor = primaryColor,
                                                contentColor = onPrimaryColor
                                            )
                                        ) {
                                            Icon(
                                                imageVector = Icons.Filled.SupportAgent,
                                                contentDescription = null,
                                                modifier = Modifier.size(18.dp)
                                            )
                                            Spacer(modifier = Modifier.width(6.dp))
                                            Text(
                                                text = if (isArabic) "تحويل للايف شات" else "Transfer to Live Chat",
                                                fontSize = 12.sp,
                                                fontWeight = FontWeight.Bold
                                            )
                                        }
                                    }
                                }
                            }
                        }

                        if (isSending) {
                            Row(
                                verticalAlignment = Alignment.CenterVertically,
                                horizontalArrangement = Arrangement.spacedBy(8.dp)
                            ) {
                                CircularProgressIndicator(
                                    modifier = Modifier.size(16.dp),
                                    strokeWidth = 2.dp,
                                    color = primaryColor
                                )
                                Text(
                                    text = if (isArabic) "جاري البحث في المتجر..." else "Searching store...",
                                    color = mutedColor,
                                    fontSize = 12.sp
                                )
                            }
                        }
                    }

                    Row(
                        modifier = Modifier
                            .fillMaxWidth()
                            .background(containerColor)
                            .padding(horizontal = 12.dp, vertical = 10.dp),
                        verticalAlignment = Alignment.CenterVertically,
                        horizontalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        OutlinedTextField(
                            value = inputText,
                            onValueChange = { inputText = it },
                            placeholder = {
                                Text(
                                    text = if (isArabic) "اسأل عن منتج أو سعر..." else "Ask about a product or price...",
                                    fontSize = 13.sp,
                                    color = mutedColor
                                )
                            },
                            singleLine = true,
                            modifier = Modifier.weight(1f),
                            shape = RoundedCornerShape(24.dp),
                            colors = OutlinedTextFieldDefaults.colors(
                                focusedBorderColor = primaryColor,
                                unfocusedBorderColor = outlineColor,
                                focusedTextColor = onSurfaceColor,
                                unfocusedTextColor = onSurfaceColor
                            )
                        )
                        IconButton(
                            onClick = { sendQuestion() },
                            enabled = !isSending && inputText.isNotBlank(),
                            modifier = Modifier
                                .size(44.dp)
                                .clip(CircleShape)
                                .background(
                                    if (!isSending && inputText.isNotBlank()) primaryColor else outlineColor
                                )
                        ) {
                            Icon(
                                imageVector = Icons.AutoMirrored.Filled.Send,
                                contentDescription = if (isArabic) "إرسال" else "Send",
                                tint = if (!isSending && inputText.isNotBlank()) onPrimaryColor else mutedColor,
                                modifier = Modifier.size(20.dp)
                            )
                        }
                    }
                }
            }
        }
    }
}

private fun NavHostController.navigateFast(route: String) {
    navigate(route) {
        launchSingleTop = true
    }
}

private fun NavHostController.navigateTab(route: String) {
    navigate(route) {
        popUpTo("home") {
            saveState = true
        }
        launchSingleTop = true
        restoreState = true
    }
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        SouqStore.init(this)
        Coil.setImageLoader(
            ImageLoader.Builder(this)
                .memoryCache {
                    MemoryCache.Builder(this)
                        .maxSizePercent(0.25)
                        .build()
                }
                .diskCache {
                    DiskCache.Builder()
                        .directory(cacheDir.resolve("image_cache"))
                        .maxSizeBytes(100L * 1024 * 1024)
                        .build()
                }
                .crossfade(false)
                .allowHardware(true)
                .respectCacheHeaders(false)
                .build()
        )
        enableEdgeToEdge()
        setContent {
            var isDark by remember { mutableStateOf(true) }
            var isEnglish by remember { mutableStateOf(false) }
            val direction = if (isEnglish) LayoutDirection.Ltr else LayoutDirection.Rtl
            val navController = rememberNavController()
            val backStackEntry by navController.currentBackStackEntryAsState()
            val currentRoute = backStackEntry?.destination?.route ?: ""

            SouqElAsrTheme(darkTheme = isDark) {
                CompositionLocalProvider(LocalLayoutDirection provides direction) {
                    Box(modifier = Modifier.fillMaxSize()) {
                        NavHost(
                            navController = navController,
                            startDestination = "launch_splash",
                            enterTransition = { EnterTransition.None },
                            exitTransition = { ExitTransition.None },
                            popEnterTransition = { EnterTransition.None },
                            popExitTransition = { ExitTransition.None }
                        ) {
                            composable("launch_splash") {
                                BrandLaunchSplashScreen(
                                    onTimeout = {
                                        navController.navigate("login") {
                                            popUpTo("launch_splash") { inclusive = true }
                                        }
                                    }
                                )
                            }

                            composable("splash") {
                                SplashScreen(
                                    isEnglish = isEnglish,
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onToggleTheme = { isDark = !isDark },
                                    onEnterHome = {
                                        navController.navigate("home") {
                                            popUpTo("splash") { inclusive = true }
                                        }
                                    },
                                    onOpenAdmin = {
                                        navController.navigateFast("login")
                                    }
                                )
                            }

                            composable("login") {
                                LoginScreen(
                                    isEnglish = isEnglish,
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onToggleTheme = { isDark = !isDark },
                                    onLoginSuccessCustomer = {
                                        navController.navigate("home") {
                                            popUpTo("login") { inclusive = true }
                                        }
                                    },
                                    onLoginSuccessAdmin = {
                                        navController.navigate("admin") {
                                            popUpTo("login") { inclusive = true }
                                        }
                                    },
                                    onBack = { navController.popBackStack() }
                                )
                            }

                            composable("home") {
                                HomeScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onNavigateToProducts = { cat ->
                                        val safeCat = Uri.encode(cat ?: "all")
                                        navController.navigateFast("products/$safeCat")
                                    },
                                    onNavigateToProductDetail = { id: String, type: String ->
                                        val safeId = Uri.encode(id)
                                        val safeType = Uri.encode(type)
                                        navController.navigateFast("product/$safeId/$safeType")
                                    },
                                    onNavigateToCart = {
                                        navController.navigateTab("cart")
                                    },
                                    onNavigateToFavorites = {
                                        navController.navigateTab("favorites")
                                    },
                                    onNavigateToBranches = {
                                        navController.navigateTab("branches")
                                    },
                                    onNavigateToSupport = {
                                        navController.navigateTab("support")
                                    },
                                    onNavigateToOrders = {
                                        navController.navigateTab("orders")
                                    },
                                    onNavigateToCompare = {
                                        navController.navigateTab("compare")
                                    },
                                    onNavigateToAbout = {
                                        navController.navigateTab("about")
                                    },
                                    onNavigateToEvent = {
                                        navController.navigateFast("event")
                                    }
                                )
                            }

                            composable(
                                route = "products/{cat}",
                                arguments = listOf(
                                    navArgument("cat") { type = NavType.StringType }
                                )
                            ) { backStackEntry ->
                                val cat = backStackEntry.arguments?.getString("cat")
                                ProductsScreen(
                                    initialCategory = if (cat == "all") null else cat,
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToProductDetail = { id: String, type: String ->
                                        val safeId = Uri.encode(id)
                                        val safeType = Uri.encode(type)
                                        navController.navigateFast("product/$safeId/$safeType")
                                    },
                                    onNavigateToCart = {
                                        navController.navigateTab("cart")
                                    },
                                    onNavigateToFavorites = {
                                        navController.navigateTab("favorites")
                                    }
                                )
                            }

                            composable(
                                route = "product/{id}/{type}",
                                arguments = listOf(
                                    navArgument("id") { type = NavType.StringType },
                                    navArgument("type") { type = NavType.StringType }
                                )
                            ) { backStackEntry ->
                                val productId = backStackEntry.arguments?.getString("id") ?: ""
                                val productType = backStackEntry.arguments?.getString("type") ?: "منتج"
                                ProductDetailsScreen(
                                    productId = productId,
                                    productType = productType,
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToCart = {
                                        navController.navigateTab("cart")
                                    },
                                    onNavigateToFavorites = {
                                        navController.navigateTab("favorites")
                                    },
                                    onNavigateToProduct = { id: String, type: String ->
                                        val safeId = Uri.encode(id)
                                        val safeType = Uri.encode(type)
                                        navController.navigateFast("product/$safeId/$safeType")
                                    }
                                )
                            }

                            composable("cart") {
                                ShoppingCartScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCheckout = { navController.navigateFast("checkout") }
                                )
                            }

                            composable("favorites") {
                                FavoritesScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToBranches = { navController.navigateTab("branches") },
                                    onNavigateToProductDetail = { id: String, type: String ->
                                        val safeId = Uri.encode(id)
                                        val safeType = Uri.encode(type)
                                        navController.navigateFast("product/$safeId/$safeType")
                                    }
                                )
                            }

                            composable("branches") {
                                BranchesScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToSupport = { navController.navigateTab("support") }
                                )
                            }

                            composable("support") {
                                SupportChatScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToOrders = { navController.navigateTab("orders") }
                                )
                            }

                            composable("orders") {
                                MyOrdersScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToCheckout = { navController.navigateFast("checkout") }
                                )
                            }

                            composable("checkout") {
                                CouponsLuckyWheelCheckoutScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToAdmin = { navController.navigateFast("admin") }
                                )
                            }

                            composable("admin") {
                                OwnerAdminDashboardScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") }
                                )
                            }

                            composable("event") {
                                SouqElAsrEventScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() }
                                )
                            }

                            composable("about") {
                                AboutStoreReturnPolicyScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToBranches = { navController.navigateTab("branches") }
                                )
                            }

                            composable("compare") {
                                ProductComparisonScreen(
                                    isDark = isDark,
                                    isArabic = !isEnglish,
                                    onToggleTheme = { isDark = !isDark },
                                    onToggleLang = { isEnglish = !isEnglish },
                                    onBack = { navController.popBackStack() },
                                    onNavigateToHome = { navController.navigateTab("home") },
                                    onNavigateToFavorites = { navController.navigateTab("favorites") },
                                    onNavigateToCart = { navController.navigateTab("cart") },
                                    onNavigateToProducts = { navController.navigateFast("products/all") },
                                    onNavigateToProductDetail = { id: String, type: String ->
                                        val safeId = Uri.encode(id)
                                        val safeType = Uri.encode(type)
                                        navController.navigateFast("product/$safeId/$safeType")
                                    }
                                )
                            }
                        }

                        if (currentRoute !in setOf("launch_splash", "splash", "login", "admin", "")) {
                            SouqAiChatOverlay(
                                isDark = isDark,
                                isArabic = !isEnglish,
                                onNavigateToSupport = {
                                    navController.navigateTab("support")
                                },
                                onNavigateToProductDetail = { id, type ->
                                    val safeId = Uri.encode(id)
                                    val safeType = Uri.encode(type)
                                    navController.navigateFast("product/$safeId/$safeType")
                                }
                            )
                        }
                    }
                }
            }
        }
    }
}
```
