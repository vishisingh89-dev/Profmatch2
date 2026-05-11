from __future__ import annotations

import os
from typing import Any, Dict, List, Optional

import requests
import streamlit as st


BASE_URL = "https://api.openalex.org"


def get_api_key() -> Optional[str]:
    """Read OpenAlex API key from Streamlit secrets or environment variables."""
    key = None

    try:
        key = st.secrets.get("OPENALEX_API_KEY")
    except Exception:
        key = None

    return key or os.getenv("OPENALEX_API_KEY")


def openalex_get(endpoint: str, params: Optional[Dict[str, Any]] = None) -> Dict[str, Any]:
    """Small OpenAlex GET helper."""
    params = params or {}

    api_key = get_api_key()
    if api_key:
        params["api_key"] = api_key

    response = requests.get(
        f"{BASE_URL}/{endpoint}",
        params=params,
        timeout=30,
    )
    response.raise_for_status()
    return response.json()


def resolve_institution(name: str) -> Dict[str, Any]:
    """Resolve institution name to an OpenAlex institution record."""
    data = openalex_get("institutions", {"search": name, "per_page": 5})
    results = data.get("results", [])

    if not results:
        raise ValueError(f"No institution found for: {name}")

    best = results[0]

    return {
        "id": best["id"],
        "short_id": best["id"].split("/")[-1],
        "name": best["display_name"],
        "ror": best.get("ror"),
        "country_code": best.get("country_code"),
        "works_count": best.get("works_count"),
    }


def search_works_by_area(
    institution_id: str,
    research_area: str,
    from_year: int,
    max_pages: int = 3,
) -> List[Dict[str, Any]]:
    """Search OpenAlex works by institution, research-area text, and publication year."""
    works = []
    cursor = "*"

    filters = ",".join([
        f"authorships.institutions.id:{institution_id}",
        f"title_and_abstract.search:{research_area}",
        f"publication_year:>{from_year - 1}",
        "is_retracted:false",
    ])

    for _ in range(max_pages):
        data = openalex_get("works", {
            "filter": filters,
            "per_page": 100,
            "cursor": cursor,
            "sort": "publication_date:desc",
        })

        works.extend(data.get("results", []))
        cursor = data.get("meta", {}).get("next_cursor")

        if not cursor:
            break

    return works
