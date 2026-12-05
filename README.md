import streamlit as st
import pandas as pd
import requests
import time
from datetime import datetime, time as dtime
from urllib.parse import quote

st.set_page_config(page_title="TOPU SCANNER - PRO", layout="wide")
st.title("🔥 TOPU SCANNER - PRO LIVE")
st.caption("VWAP + EMA 9-21-26 + Buy/Sell + Volume Spike | Sab BAHAR Sidebar me!")

# ============================================================
#  SIDEBAR - BAHAR WALA BOX - SAB YAHIN DALNA HAI
# ============================================================
st.sidebar.header("🔑 SAB KUCH YAHAN DALO - CODE ME KUCH NAHI!")

UPSTOX_TOKEN = st.sidebar.text_input("1. Upstox Token Dalo", type="password", placeholder="Upstox se mila token yahan paste karo")
TELEGRAM_TOKEN = st.sidebar.text_input("2. Telegram Bot Token", type="password", placeholder="BotFather wala")
TELEGRAM_CHAT_ID = st.sidebar.text_input("3. Telegram Chat ID", placeholder="userinfobot wala")
ENABLE_TELEGRAM = st.sidebar.checkbox("Telegram Alert ON", value=True)
AUTO_REFRESH = st.sidebar.checkbox("Auto Refresh ON (30 sec)", value=True)

INTERVAL = st.sidebar.selectbox("EMA Candle Interval", ["1minute", "5minute", "15minute"], index=1)
MIN_RANGE_PCT = st.sidebar.slider("Min Range %", 0.5, 5.0, 1.5, 0.1)
MIN_VOLUME = st.sidebar.number_input("Min Volume", value=100000, step=10000)

if st.sidebar.button("💾 SAVE KARO", use_container_width=True):
    st.session_state['upstox'] = UPSTOX_TOKEN
    st.session_state['tg_token'] = TELEGRAM_TOKEN
    st.session_state['tg_chat'] = TELEGRAM_CHAT_ID
    st.sidebar.success("✅ Save Ho Gaya!")

if st.sidebar.button("📩 Telegram Test Bhejo", use_container_width=True):
    if TELEGRAM_TOKEN and TELEGRAM_CHAT_ID:
        url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
        r = requests.post(url, json={"chat_id": TELEGRAM_CHAT_ID, "text": "✅ TOPU! Telegram Jud Gaya! Ab STRONG BULLISH aate hi yahan aayega!"})
        if r.status_code == 200:
            st.sidebar.success("✅ Telegram pe gaya! Check karo!")
        else:
            st.sidebar.error(f"Token/ID galat hai! {r.text[:100]}")
    else:
        st.sidebar.warning("Pehle Token aur ID dalo!")

if not UPSTOX_TOKEN:
    st.warning("👈 Pehle Left Side me Upstox Token dalo, fir Scanner chalega!")
    st.stop()

# ============================================================
#  STOCKS LIST - 500 TAK ADD KAR SAKTE HO
# ============================================================
stocks = {
    "RELIANCE": "NSE_EQ|INE002A01018", "TCS": "NSE_EQ|INE467B01029",
    "HDFCBANK": "NSE_EQ|INE040A01034", "INFY": "NSE_EQ|INE009A01021",
    "ICICIBANK": "NSE_EQ|INE090A01021", "SBIN": "NSE_EQ|INE062A01020",
    "BHARTIARTL": "NSE_EQ|INE397D01024", "TATAMOTORS": "NSE_EQ|INE155A01022",
    "ADANIENT": "NSE_EQ|INE423A01024", "BAJFINANCE": "NSE_EQ|INE296A01024",
    "LT": "NSE_EQ|INE018A01030", "AXISBANK": "NSE_EQ|INE238A01034",
    "SUNPHARMA": "NSE_EQ|INE044A01036", "MARUTI": "NSE_EQ|INE585B01010",
    "TITAN": "NSE_EQ|INE280A01028", "TRENT": "NSE_EQ|INE849A01020",
    "BEL": "NSE_EQ|INE167A01023", "HAL": "NSE_EQ|INE066F01012",
    "M&M": "NSE_EQ|INE101A01026", "NTPC": "NSE_EQ|INE733E01010",
}
st.sidebar.success(f"✅ Total {len(stocks)} Stock Load Hai - 500 tak badha sakte ho!")

# ============================================================
#  FUNCTIONS - TERA PURANA LOGIC SAME HAI
# ============================================================
_ema_cache = {}

def is_market_open():
    now = datetime.now()
    if now.weekday() >= 5:
        return False
    return dtime(9, 15) <= now.time() <= dtime(15, 30)

def send_telegram(msg):
    if not ENABLE_TELEGRAM or not TELEGRAM_TOKEN or not TELEGRAM_CHAT_ID:
        return
    try:
        url = f"https://api.telegram.org/bot{TELEGRAM_TOKEN}/sendMessage"
        requests.post(url, json={"chat_id": TELEGRAM_CHAT_ID, "text": msg}, timeout=10)
    except Exception as e:
        st.sidebar.error(f"Telegram Error: {e}")

def get_ema_data(access_token, instrument_key):
    now_ts = time.time()
    if instrument_key in _ema_cache:
        cached_time, cached_data = _ema_cache[instrument_key]
        if now_ts - cached_time < 60:
            return cached_data
    encoded_key = quote(instrument_key, safe="")
    url = f"https://api.upstox.com/v2/historical-candle/intraday/{encoded_key}/{INTERVAL}"
    headers = {"Accept": "application/json", "Authorization": f"Bearer {access_token}"}
    try:
        resp = requests.get(url, headers=headers, timeout=15)
        if resp.status_code != 200:
            return None
        candles = resp.json().get("data", {}).get("candles", [])
        if len(candles) < 10:
            return None
        candles = sorted(candles, key=lambda x: x[0])
        df = pd.DataFrame(candles, columns=["time", "open", "high", "low", "close", "volume", "oi"])
        df["ema9"] = df["close"].ewm(span=9, adjust=False, min_periods=1).mean()
        df["ema21"] = df["close"].ewm(span=21, adjust=False, min_periods=1).mean()
        df["ema26"] = df["close"].ewm(span=26, adjust=False, min_periods=1).mean()
        last = df.iloc[-1]
        avg_vol = df["volume"].mean() if len(df) > 0 else 0
        result = {
            "EMA9": round(float(last["ema9"]), 2),
            "EMA21": round(float(last["ema21"]), 2),
            "EMA26": round(float(last["ema26"]), 2),
            "AvgCandleVol": round(float(avg_vol), 0),
            "LastCandleVol": int(last["volume"]),
        }
        _ema_cache[instrument_key] = (now_ts, result)
        return result
    except Exception as e:
        return None

def get_pro_market_scan(access_token, stock_dict):
    url = "https://api.upstox.com/v2/market-quote/quotes"
    headers = {"Accept": "application/json", "Authorization": f"Bearer {access_token}"}
    keys_list = list(stock_dict.values())
    key_to_name = {v: k for k, v in stock_dict.items()}
    results = []
    progress = st.progress(0)
    total = len(keys_list)
    done = 0

    for i in range(0, len(keys_list), 500):
        batch_keys = ",".join(keys_list[i:i + 500])
        data = None
        for attempt in range(3):
            try:
                response = requests.get(url, headers=headers, params={"instrument_key": batch_keys}, timeout=15)
                if response.status_code == 401:
                    st.error("❌ Token expire ho gaya! Naya token daal kar dobara chalao.")
                    return pd.DataFrame()
                if response.status_code == 429:
                    st.warning("Rate limit aa gaya, 5 sec ruk rahe hain...")
                    time.sleep(5)
                    continue
                if response.status_code != 200:
                    break
                data = response.json().get("data", {})
                break
            except Exception as e:
                time.sleep(2)
        if not data:
            continue
        for key, info in data.items():
            done += 1
            progress.progress(done / total)
            stock_name = key_to_name.get(key, info.get("symbol", key))
            ohlc = info.get("ohlc", {})
            ltp = info.get("last_price", 0) or 0
            prev_close = ohlc.get("close", 0) or 0
            open_price = ohlc.get("open", 0) or 0
            high = ohlc.get("high", 0) or 0
            low = ohlc.get("low", 0) or 0
            vwap = info.get("average_price", 0) or 0
            volume = info.get("volume", 0) or 0
            buy_qty = info.get("total_buy_quantity", 0) or 0
            sell_qty = info.get("total_sell_quantity", 0) or 0
            if prev_close <= 0 or low <= 0 or high <= 0 or volume < MIN_VOLUME:
                continue
            change_pct = ((ltp - prev_close) / prev_close) * 100
            range_pct = ((high - low) / low) * 100
            if range_pct < MIN_RANGE_PCT:
                continue
            vwap_diff_pct = ((ltp - vwap) / vwap) * 100 if vwap > 0 else 0
            bs_ratio = round(buy_qty / sell_qty, 2) if sell_qty > 0 else 99.99
            dist_from_high = ((high - ltp) / high) * 100
            ema9 = ema21 = ema26 = 0
            ema_status = "OFF"
            vol_spike = 0
            ema_data = get_ema_data(access_token, key)
            if ema_data:
                ema9, ema21, ema26 = ema_data["EMA9"], ema_data["EMA21"], ema_data["EMA26"]
                if ema9 > ema21 > ema26:
                    ema_status = "BULLISH"
                elif ema9 < ema21 < ema26:
                    ema_status = "BEARISH"
                else:
                    ema_status = "MIXED"
                if ema_data["AvgCandleVol"] > 0:
                    vol_spike = round(ema_data["LastCandleVol"] / ema_data["AvgCandleVol"], 2)
            else:
                ema_status = "DATA KAM"
            above_vwap = ltp > vwap
            ema_bull = (ema_status == "BULLISH")
            ema_bear = (ema_status == "BEARISH")
            if above_vwap and ema_bull and bs_ratio >= 1.2 and dist_from_high <= 0.5:
                signal = "STRONG BULLISH (Breakout)"
            elif above_vwap and ema_bull:
                signal = "BULLISH (EMA Aligned)"
            elif (not above_vwap) and ema_bear and bs_ratio <= 0.8:
                signal = "STRONG BEARISH"
            elif (not above_vwap) and ema_bear:
                signal = "BEARISH (EMA Aligned)"
            elif above_vwap:
                signal = "Bullish (VWAP Only)"
            elif ema_bull:
                signal = "Bullish (EMA Only)"
            else:
                signal = "Bearish"
            results.append({
                "Stock": stock_name, "LTP": round(ltp, 2), "Chg_%": round(change_pct, 2),
                "Range_%": round(range_pct, 2), "VWAP_Diff_%": round(vwap_diff_pct, 2),
                "EMA9": ema9, "EMA21": ema21, "EMA26": ema26, "EMA": ema_status,
                "Buy/Sell": bs_ratio, "From_High_%": round(dist_from_high, 2),
                "VolSpike": vol_spike, "Volume": volume, "Signal": signal,
            })
    df = pd.DataFrame(results)
    if not df.empty:
        df = df.sort_values(by="Range_%", ascending=False)
    return df

# ============================================================
#  DASHBOARD - SCAN BUTTON
# ============================================================
if not is_market_open():
    st.warning(f"Market band hai | Samay: {datetime.now().strftime('%H:%M:%S')} | 9:15 - 15:30 me khulega")

if st.button("🔍 SCAN KARO - SAB STOCK CHECK KARO", use_container_width=True):
    df_result = get_pro_market_scan(UPSTOX_TOKEN, stocks)
    if not df_result.empty:
        def color_signal(val):
            if "STRONG BULLISH" in val: return "background-color: green; color: white; font-weight: bold"
            if "STRONG BEARISH" in val: return "background-color: red; color: white; font-weight: bold"
            if "BULLISH" in val: return "background-color: #d4edda"
            if "BEARISH" in val: return "background-color: #f8d7da"
            return ""
        st.dataframe(df_result.style.applymap(color_signal, subset=['Signal']), use_container_width=True, height=600)
        strong = df_result[df_result["Signal"].str.contains("STRONG BULLISH")]
        strong_bear = df_result[df_result["Signal"].str.contains("STRONG BEARISH")]
        if not strong.empty:
            st.balloons()
            st.error(f"🚨 TOPU ALERT! {len(strong)} STRONG BULLISH Mila!")
            for _, r in strong.iterrows():
                st.write(f"🔥 **{r['Stock']}** - {r['Signal']} @ Rs.{r['LTP']} | Range {r['Range_%']}% | EMA {r['EMA']} | Buy/Sell {r['Buy/Sell']} | VolSpike {r['VolSpike']}")
                send_telegram(f"🚨 STRONG BULLISH: {r['Stock']} @ {r['LTP']} | Range {r['Range_%']}% | EMA {r['EMA']} | Buy/Sell {r['Buy/Sell']} | Time {datetime.now().strftime('%H:%M:%S')}")
            st.markdown("""<audio autoplay><source src="https://www.soundjay.com/buttons/beep-01a.wav"></audio>""", unsafe_allow_html=True)
        if not strong_bear.empty:
            st.warning(f"🔴 {len(strong_bear)} STRONG BEARISH bhi hai - SELL side dekh lo!")
            for _, r in strong_bear.iterrows():
                st.write(f"🔴 **{r['Stock']}** - {r['Signal']} @ Rs.{r['LTP']}")
        if strong.empty and strong_bear.empty:
            st.info("Abhi koi STRONG signal nahi hai - 20 me se koi bhi BULLISH nahi hua, thoda wait karo! Scanner har 30 sec me khud check karega.")
        csv = df_result.to_csv(index=False).encode('utf-8')
        st.download_button("📥 Aaj ka Data Download Karo (CSV)", csv, f"topu_{datetime.now().strftime('%Y%m%d_%H%M')}.csv", "text/csv")
        if AUTO_REFRESH:
            time.sleep(30)
            st.rerun()
    else:
        st.warning("Abhi koi bhi stock filter ki sharton ko poora nahi kar raha hai - Range 1.5% se kam hai ya Volume kam hai. Range kam karke try karo!")
        st.info("💡 Tip: Left Side me Min Range % ko 1.5 se 0.8 kar do, to zyada stock aayenge!")

st.info("💡 Kaise Chalega: Left me Token dalo -> SCAN KARO dabao -> STRONG aate hi Beep + Gubbare + Telegram aayega! 500 tak stock isi list me add kar sakte ho!")
