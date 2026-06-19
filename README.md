# =====================================
# FINE CLASSES (ORDER MATTERS)
# =====================================
FINE_CLASSES = [
    "Drilling", 
    "Excavator", 
    "Grinding",
    "Children_playing", 
    "Crowd", 
    "Street_music",
    "Compressor", 
    "Generator", 
    "Machinery",
    "Birds", 
    "Rain",
    "Wind",
    "Honking", 
    "Siren", 
    "Vehicle_passing",
    "Aircraft", 
    "Train"
]

# =====================================
# COARSE LABELS
# =====================================
COARSE_LABELS = [
    "Traffic",
    "Construction",
    "Human_activity",
    "Industrial",
    "Natural",
    "Others (Transportation)"
]

# =====================================
# YOUR EXACT FOLDER NAMES
# =====================================
COARSE_FOLDER_MAP = {
    "Traffic": "Traffic",
    "Construction": "Construction",
    "Human_Activity": "Human_activity",
    "Industrial": "Industrial",
    "Natural": "Natural",
    "Others (Transoprtation)": "Others (Transportation)"  
}

# =====================================
# LOWERCASE → ORIGINAL NAME
# =====================================
FINE_NAME_MAP = {c.lower(): c for c in FINE_CLASSES}

# =====================================
# INDEX MAPPINGS
# =====================================
FINE_TO_IDX = {c: i for i, c in enumerate(FINE_CLASSES)}
COARSE_TO_IDX = {c: i for i, c in enumerate(COARSE_LABELS)}

# =====================================
# FINE → COARSE INDEX MAP
# =====================================
FINE_TO_COARSE_IDX = {
    "Honking": COARSE_TO_IDX["Traffic"],
    "Siren": COARSE_TO_IDX["Traffic"],
    "Vehicle_passing": COARSE_TO_IDX["Traffic"],

    "Drilling": COARSE_TO_IDX["Construction"],
    "Excavator": COARSE_TO_IDX["Construction"],
    "Grinding": COARSE_TO_IDX["Construction"],

    "Children_playing": COARSE_TO_IDX["Human_activity"],
    "Crowd": COARSE_TO_IDX["Human_activity"],
    "Street_music": COARSE_TO_IDX["Human_activity"],

    "Compressor": COARSE_TO_IDX["Industrial"],
    "Generator": COARSE_TO_IDX["Industrial"],
    "Machinery": COARSE_TO_IDX["Industrial"],

    "Birds": COARSE_TO_IDX["Natural"],
    "Rain": COARSE_TO_IDX["Natural"],
    "Wind": COARSE_TO_IDX["Natural"],

    "Aircraft": COARSE_TO_IDX["Others (Transportation)"],
    "Train": COARSE_TO_IDX["Others (Transportation)"],
}
