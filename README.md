from __future__ import annotations

from collections import Counter, defaultdict
from typing import Any, Dict, List
import math


def extract_candidates(works: List[Dict[str, Any]], institution_id: str) -> List[Dict[str, Any]]:
    """Extract institution-affiliated authors from matching OpenAlex works."""
    candidates = defaultdict(lambda: {
        "author_id": None,
        "name": None,
        "matching_works": [],
        "years": Counter(),
        "topics": Counter(),
        "keywords": Counter(),
        "citations": 0,
        "last_author_count": 0,
        "corresponding_count": 0,
    })

    for work in works:
        year = work.get("publication_year")
        topic = None

        if work.get("primary_topic"):
            topic = work["primary_topic"].get("display_name")

        keywords = [
            k.get("display_name")
            for k in work.get("keywords", [])
            if k.get("display_name")
        ]

        authorships = work.get("authorships", [])

        for idx, authorship in enumerate(authorships):
            author = authorship.get("author", {})
            author_id = author.get("id")
            author_name = author.get("display_name")

            institutions = authorship.get("institutions", [])
            institution_ids = {i.get("id") for i in institutions}

            if institution_id in institution_ids and author_id:
                record = candidates[author_id]
                record["author_id"] = author_id
                record["name"] = author_name

                if idx == len(authorships) - 1:
                    record["last_author_count"] += 1

                if authorship.get("is_corresponding"):
                    record["corresponding_count"] += 1

                record["matching_works"].append({
                    "title": work.get("display_name"),
                    "year": year,
                    "doi": work.get("doi"),
                    "cited_by_count": work.get("cited_by_count", 0),
                    "openalex_id": work.get("id"),
                    "primary_topic": topic,
                    "landing_page_url": (
                        work.get("primary_location", {})
                        .get("landing_page_url")
                    ) if work.get("primary_location") else None,
                })

                if year:
                    record["years"][year] += 1

                if topic:
                    record["topics"][topic] += 1

                for keyword in keywords:
                    record["keywords"][keyword] += 1

                record["citations"] += work.get("cited_by_count", 0)

    return list(candidates.values())


def _safe_norm(value: float, max_value: float) -> float:
    if not max_value:
        return 0.0
    return min(value / max_value, 1.0)


def score_candidates(candidates: List[Dict[str, Any]], from_year: int) -> List[Dict[str, Any]]:
    """Score possible faculty/PI matches.

    OpenAlex does not have a formal PI/faculty field, so this score uses:
    - matching publication count
    - recent activity
    - last-author/corresponding-author signal
    - citation signal
    """
    if not candidates:
        return []

    max_works = max(len(c["matching_works"]) for c in candidates) or 1
    max_cites = max(c["citations"] for c in candidates) or 1
    max_pi_signal = max(
        c.get("last_author_count", 0) + c.get("corresponding_count", 0)
        for c in candidates
    ) or 1

    ranked = []

    for c in candidates:
        publication_count = len(c["matching_works"])
        recent_count = sum(
            count for year, count in c["years"].items()
            if year and year >= from_year
        )

        publication_score = _safe_norm(publication_count, max_works)
        recent_score = min(recent_count / 5, 1.0)
        citation_score = _safe_norm(math.log1p(c["citations"]), math.log1p(max_cites))
        pi_signal = c.get("last_author_count", 0) + c.get("corresponding_count", 0)
        pi_score = _safe_norm(pi_signal, max_pi_signal)

        score = (
            0.35 * publication_score +
            0.30 * recent_score +
            0.20 * pi_score +
            0.15 * citation_score
        )

        ranked.append({
            **c,
            "match_score": round(score * 100, 1),
            "publication_count": publication_count,
            "recent_publication_count": recent_count,
            "top_topics": c["topics"].most_common(8),
            "top_keywords": c["keywords"].most_common(8),
        })

    return sorted(ranked, key=lambda x: x["match_score"], reverse=True)


def similar_candidates(target: Dict[str, Any], candidates: List[Dict[str, Any]], limit: int = 5) -> List[Dict[str, Any]]:
    """Find similar author profiles based on overlapping topics and keywords."""
    target_terms = Counter()

    for topic, count in target.get("top_topics", []):
        target_terms[topic] += count * 2

    for keyword, count in target.get("top_keywords", []):
        target_terms[keyword] += count

    similarities = []

    for candidate in candidates:
        if candidate["author_id"] == target["author_id"]:
            continue

        candidate_terms = Counter()

        for topic, count in candidate.get("top_topics", []):
            candidate_terms[topic] += count * 2

        for keyword, count in candidate.get("top_keywords", []):
            candidate_terms[keyword] += count

        shared_terms = set(target_terms) & set(candidate_terms)

        if not shared_terms:
            similarity = 0.0
        else:
            numerator = sum(target_terms[t] * candidate_terms[t] for t in shared_terms)
            target_norm = math.sqrt(sum(v * v for v in target_terms.values()))
            candidate_norm = math.sqrt(sum(v * v for v in candidate_terms.values()))
            similarity = numerator / (target_norm * candidate_norm) if target_norm and candidate_norm else 0.0

        similarities.append({
            "name": candidate["name"],
            "author_id": candidate["author_id"],
            "match_score": candidate["match_score"],
            "similarity": round(similarity * 100, 1),
            "shared_topics": list(shared_terms)[:5],
        })

    return sorted(similarities, key=lambda x: x["similarity"], reverse=True)[:limit]
