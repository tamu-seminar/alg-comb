---
layout: default
---

<script>
  window.MathJax = {
    tex: {
      inlineMath: [['$', '$'], ['\\(', '\\)']],
      displayMath: [['$$', '$$'], ['\\[', '\\]']]
    },
    svg: { fontCache: 'global' }
  };
</script>

<script src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js" async></script>


# Spring 2027

This seminar meets on Fridays 3:00-3:50 PM in Blocker 302.

The organizers are [Sarah Witherspoon](https://people.tamu.edu/~sjw/) and [Galen Dorpalen-Barry](https://galen.dorpalen-barry.org/).

| Date              | Speaker | Title | Other                           |
|-------------------|---------|-------|---------------------------------|
| January 15, 2027  |         |       | No seminar, MLK Day (observed)  |
| January 22, 2027  |         |       | No seminar, [Geometry in Depth](https://hhuang235.github.io/gid27.html) (Jan 23–24) |
| January 29, 2027  |         |       |                                 |
| February 5, 2027  | [Justin Lacini](https://people.tamu.edu/~jlacini/index)        |       |                                 |
| February 12, 2027 |         |       |                                 |
| February 19, 2027 |         |       |                                 |
| February 26, 2027 | [Amy Huang](https://hhuang235.github.io/index.html)        |       |                                 |
| March 5, 2027     |         |       |                                 |
| March 12, 2027    |         |       |                                 |
| March 19, 2027    |         |       | No seminar, Spring Break        |
| March 26, 2027    |         |       | No seminar, Reading Day         |
| April 2, 2027     | [Sinai Robins](https://sites.google.com/site/sinairobins)        |       |                                 |
| April 9, 2027     |         |       |                                 |
| April 16, 2027    |         |       | No seminar, [Texas Algebraic Geometry Symposium](https://franksottile.github.io/conferences/TAGS27/index.html) (Apr 16–18) |
| April 23, 2027    |         |       | Note: [CombinaTexas](https://sites.google.com/tamu.edu/combinatexas-conferenece/home) (Apr 24–25)                                |
| April 30, 2027    |         |       |  | <!-- Maybe: algebra meeting -->
| May 7, 2027       |         |       | No seminar, finals              |

# Past Semesters
- [Fall 2026](2026_2.md)
- [Spring 2026](2026_1.md)
- [Fall 2025](2025_2.md)


# Related Links
- [Texas A&M Geometry Seminar](https://tamu-seminar.github.io/geometry/) 
- [Departmental seminar website](https://artsci.tamu.edu/mathematics/research/seminars/algebra-combinatorics/index.html)
- [Departmental website of the algebra and combinatorics group](https://artsci.tamu.edu/mathematics/research/algebra-combinatorics/index.html#Algebra%20and%20Combinatorics) (not current!)


<!-- abstracts -->


<!-- Code that makes the pop-up windows -->

<style>
/* Modal background */
#abstract-modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0,0,0,0.5);
  display: none;
  z-index: 1000;
}

/* Modal box */
#abstract-modal {
  background: white;
  width: 80%;
  max-width: 700px;
  margin: 5% auto;
  padding: 20px;
  border-radius: 8px;
  position: relative;
  overflow-y: auto;
  max-height: 90vh;
  font-family: Arial, sans-serif;
}

/* Close button */
#abstract-modal-close {
  position: absolute;
  top: 10px;
  right: 15px;
  font-size: 20px;
  cursor: pointer;
}
</style>

<div id="abstract-modal-overlay"
     role="dialog"
     aria-modal="true"
     aria-labelledby="abstract-modal-title"
     style="display:none;"
     onclick="closeAbstractModal(event)">
  <div id="abstract-modal" onclick="event.stopPropagation()">
    <button id="abstract-modal-close"
            aria-label="Close abstract modal"
            onclick="closeAbstractModal()">&times;</button>
    <h2 id="abstract-modal-title">Abstract</h2>
    <div id="abstract-modal-content" tabindex="0"></div>
  </div>
</div>

<script>
function showAbstract(id) {
  const content = document.getElementById(id).innerHTML;
  document.getElementById('abstract-modal-content').innerHTML = content;

  const overlay = document.getElementById('abstract-modal-overlay');
  overlay.style.display = 'block';

  // Move focus into the modal
  document.getElementById('abstract-modal').focus();

  // Add Esc key support
  document.addEventListener('keydown', escCloseHandler);
}

function closeAbstractModal(event) {
  if (!event || event.target.id === 'abstract-modal-overlay' || event.target.id === 'abstract-modal-close') {
    document.getElementById('abstract-modal-overlay').style.display = 'none';

    // Remove Esc key support
    document.removeEventListener('keydown', escCloseHandler);
  }
}

function escCloseHandler(e) {
  if (e.key === 'Escape') {
    closeAbstractModal();
  }
}
</script>
