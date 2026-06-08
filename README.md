# ==============================================================================
# 1. DEPENDENCIES
# ==============================================================================
import json
import urllib.parse
import requests
import ipywidgets as widgets
from IPython.display import display, HTML

# ==============================================================================
# 2. HIGH-CONTRAST PROFESSIONAL LABORATORY INTERFACE (CSS)
# ==============================================================================
UI_CSS = """
<style>
    @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,600;1,500&display=swap');
    
    .lab-container {
        background: #11141a;
        font-family: 'Plus Jakarta Sans', sans-serif;
        padding: 40px;
        border-radius: 16px;
        border: 1px solid #2e2416;
        max-width: 800px;
        margin: 20px auto;
        box-shadow: 0 20px 40px rgba(0,0,0,0.5);
    }
    .lab-title-area {
        text-align: center;
        margin-bottom: 35px;
    }
    .lab-main-title {
        font-family: 'Playfair Display', serif;
        color: #f3f4f6;
        font-size: 36px;
        font-weight: 600;
        margin: 0;
        letter-spacing: 0.5px;
    }
    .lab-main-title span {
        color: #f59e0b;
        font-style: italic;
    }
    .lab-badge {
        display: inline-block;
        font-size: 10px;
        color: #d97706;
        background: rgba(217, 119, 6, 0.08);
        border: 1px solid rgba(217, 119, 6, 0.25);
        padding: 4px 12px;
        border-radius: 4px;
        text-transform: uppercase;
        letter-spacing: 2px;
        margin-top: 12px;
        font-weight: 600;
    }
    .search-flex-row {
        display: flex;
        gap: 12px;
        margin-bottom: 25px;
    }
    .chem-glass-card {
        background: #161b24;
        border: 1px solid #232a36;
        border-left: 4px solid #f59e0b;
        padding: 20px;
        margin: 15px 0;
        border-radius: 8px;
        transition: all 0.2s ease-in-out;
    }
    .chem-glass-card:hover {
        border-color: #f59e0b;
        background: #1a202c;
        transform: translateX(4px);
    }
    .card-title-link {
        color: #f59e0b !important;
        font-size: 19px;
        font-weight: 600;
        text-decoration: none;
        display: inline-block;
    }
    .card-title-link:hover {
        color: #fbbf24 !important;
        text-decoration: underline;
    }
    .card-url-string {
        color: #10b981;
        font-size: 12px;
        margin: 4px 0 10px 0;
        word-break: break-all;
        opacity: 0.9;
    }
    .card-body-snippet {
        color: #9ca3af;
        font-size: 14px;
        line-height: 1.6;
    }
    .system-status-msg {
        color: #f59e0b;
        font-size: 13px;
        text-align: center;
        margin-top: 15px;
        font-weight: 500;
    }
</style>
"""
display(HTML(UI_CSS))

# ==============================================================================
# 3. ROBUST FAILSAFE JSON SEARCH ENGINE BACKEND
# ==============================================================================
def execute_bulletproof_search(query):
    """Queries live indices using an open JSON endpoint with automatic backup strategies."""
    if not query.strip():
        return []
        
    # Enforces absolute chemistry mapping parameters behind the scenes
    chemistry_locked_query = f"{query} chemistry chemical reaction"
    
    # Strategy A: Public JSON API Gateway
    encoded_query = urllib.parse.quote_plus(chemistry_locked_query)
    api_url = f"https://api.duckduckgo.com/?q={encoded_query}&format=json&no_html=1"
    
    headers = {
        "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) Chrome/120.0.0.0"
    }
    
    try:
        response = requests.get(api_url, headers=headers, timeout=8)
        if response.status_code == 200:
            data = response.json()
            results = []
            
            # 1. Parse Topic Related Results
            if data.get("RelatedTopics"):
                for topic in data["RelatedTopics"]:
                    if "Text" in topic and "FirstURL" in topic:
                        # Extract title safely from text snippet split arrays
                        text_content = topic["Text"]
                        title_part = text_content.split(" - ")[0] if " - " in text_content else text_content[:50] + "..."
                        results.append({
                            "title": title_part,
                            "link": topic["FirstURL"],
                            "snippet": text_content
                        })
            
            # 2. Parse Primary Abstract Definition if available
            if data.get("AbstractText") and data.get("AbstractURL"):
                results.insert(0, {
                    "title": data.get("Heading", "Abstract Definition"),
                    "link": data.get("AbstractURL"),
                    "snippet": data.get("AbstractText")
                })
                
            if results:
                return results[:8]
                
        # Strategy B: Fallback directly to an open web instance if API returns empty
        fallback_url = f"https://html.duckduckgo.com/html/?q={encoded_query}"
        fb_res = requests.get(fallback_url, headers=headers, timeout=8)
        if fb_res.status_code == 200:
            from bs4 import BeautifulSoup
            import re
            soup = BeautifulSoup(fb_res.text, "html.parser")
            fb_results = []
            for item in soup.find_all('div', class_='result'):
                t_node = item.find('a', class_='result__url')
                s_node = item.find('a', class_='result__snippet')
                if t_node and s_node:
                    raw_href = t_node['href']
                    match = re.search(r'uddg=(.*?)(&|$)', raw_href)
                    final_url = requests.utils.unquote(match.group(1)) if match else raw_href
                    fb_results.append({
                        "title": t_node.get_text(strip=True),
                        "link": final_url,
                        "snippet": s_node.get_text(strip=True)
                    })
                if len(fb_results) >= 6: break
            return fb_results
            
    except Exception as e:
        # If completely offline or restricted, provide a helpful debugging card
        return [{
            "title": "Network Request Blocked",
            "link": "https://colab.research.google.com/",
            "snippet": f"The environment framework blocked the external web request. Error details: {str(e)}"
        }]
    return []

# ==============================================================================
# 4. INTERFACE SETUP (IPYWIDGETS)
# ==============================================================================
# Header block
header_widget = widgets.HTML('''
    <div class="lab-title-area">
        <div class="lab-main-title">Chemist<span>.Search</span></div>
        <div class="lab-badge">Molecular Database Integration</div>
    </div>
''')

# Text Entry Input Field Window
input_field = widgets.Text(
    value='',
    placeholder='Enter elements, components, or reaction theories...',
    layout=widgets.Layout(width='78%', height='46px')
)
input_field.style.text_color = '#ffffff'

# Clean Professional Search Button
search_button = widgets.Button(
    description='SEARCH',
    layout=widgets.Layout(width='20%', height='46px')
)
search_button.style.button_color = '#d97706'
search_button.style.text_color = '#ffffff'

# Layout Assemblies
input_row = widgets.HBox([input_field, search_button])
input_row.add_class("search-flex-row")

results_display_panel = widgets.Output()

def execute_search_callback(b):
    """Processes search events, runs data pipeline, and renders HTML display nodes."""
    search_term = input_field.value
    
    with results_display_panel:
        results_display_panel.clear_output()
        if not search_term.strip():
            display(HTML("<p class='system-status-msg'>Please enter a scientific query.</p>"))
            return
            
        display(HTML(f"<p class='system-status-msg'>Isolating values for: <b>{search_term}</b>...</p>"))
        
        extracted_data = execute_bulletproof_search(search_term)
        
        if not extracted_data:
            display(HTML("<p class='system-status-msg'>No data matches returned. Try widening your keywords.</p>"))
            return
            
        # Build layout structure loops
        dom_string = ""
        for node in extracted_data:
            dom_string += f"""
            <div class="chem-glass-card">
                <a href="{node['link']}" target="_blank" class="card-title-link">{node['title']}</a>
                <div class="card-url-string">🧪 {node['link']}</div>
                <div class="card-body-snippet">{node['snippet']}</div>
            </div>
            """
        display(HTML(dom_string))

# Bind action listeners to search button and keyboard "Enter" key trigger
search_button.on_click(execute_search_callback)
input_field.on_submit(execute_search_callback)

# Pack everything clean inside the master laboratory theme panel wrapper
workspace_panel = widgets.VBox([header_widget, input_row, results_display_panel])
workspace_panel.add_class("lab-container")

display(workspace_panel)
