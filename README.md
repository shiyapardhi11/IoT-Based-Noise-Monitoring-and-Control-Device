# =====================================
# Fine-grained sound_type classes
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
# Coarse class grouping (hierarchical)
# =====================================
COARSE_MAP = {
    "Traffic": ["Honking", "Siren", "Vehicle_passing"],
    "Construction": ["Drilling", "Excavator", "Grinding"],
    "Human_activity": ["Children_playing", "Crowd", "street_music"],
    "Industrial": ["Compressor", "Generator", "Machinery"],
    "Natural": ["Birds", "Rain", "Wind"],
    "Others (Transportation)": ["Aircraft", "Train"]
}

# =====================================
# Coarse labels list (ORDER MATTERS)
# =====================================
COARSE_LABELS = list(COARSE_MAP.keys())
