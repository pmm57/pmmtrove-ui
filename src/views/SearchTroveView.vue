<script setup>
import { ref, reactive, onMounted, computed, watch } from 'vue';
import ArticleUrls from '@/components/ArticleUrls.vue'
import EditItem from '@/components/EditItem.vue'
import { useDoFetch } from '@/components/DoFetch.js';
import { unstringifyName } from '@/components/UnstringifyName.js';
import ModalCheckDeleteSearch from '@/components/ModalCheckDeleteSearch.vue';
import { useUserDataStore } from '@/stores/userdata';
import { useRouter } from 'vue-router';
import { useToast } from 'vue-toastification';
const toast = useToast();
const router = useRouter();
import { useNavBarStore } from '@/stores/navbar';
const navStore = useNavBarStore();
const userData = useUserDataStore();
//
import { useMagicKeys, whenever, useActiveElement } from '@vueuse/core'
import { logicAnd, logicOr } from '@vueuse/math'
const { a, i, u, t, h, s} = useMagicKeys()
const activeElement = useActiveElement()
const notTyping = computed(() =>
    !['INPUT', 'TEXTAREA'].includes(activeElement.value?.tagName)
)
const firstVisibleRow = computed(() => visibleRows.value[0] ?? null);
// Ignore and Unigore
whenever(
    logicAnd(logicOr(i,u), notTyping),
    () => {
        if (firstVisibleRow.value) {
            ignoreArticleClick(firstVisibleRow.value.rowNbr)
        }
    }
)
// Hide and Show
whenever(
    logicAnd(logicOr(h,s), notTyping),
    () => {
        if (firstVisibleRow.value) {
            hideRowClick(firstVisibleRow.value.rowNbr)
        }
    }
)
// Added to list
whenever(
    logicAnd(a, notTyping),
    () => {
        if (firstVisibleRow.value) {
            addedListClick(firstVisibleRow.value.rowNbr)
        }
    }
)
// T → open first row Trove link
whenever(
  logicAnd(t, notTyping),
  () => {
    const row = firstVisibleRow.value
    if (row) openTroveLinks(row)
  }
)
//
const loading = ref(false);
const loadingText = ref("");
const showSavedSearchesToggle = ref(false);
const showAllSearches = ref(false)
// Tracks the decadeSearch currently being combined (drives the button spinner)
const combiningDecade = ref('');
const sortColumn = ref('createdAt')
const sortDirection = ref('desc')
const showSearchToggle = ref(true);
const searchBlock = ref(false);
const searchFor = ref("");
const searchPhrase = ref(false);
const limitStates = ["ACT", "NSW", "NT", "QLD", "SA", "TAS", "VIC", "WA"];
const allStates = ref(true);
const limitState = ref("");
const allYears = ref(true);
const limitDecades = ["1800-1809", "1810-1819", "1820-1829", "1830-1839", "1840-1849", "1850-1859", "1860-1869", "1870-1879", "1880-1889", "1890-1899", "1900-1909", "1910-1919", "1920-1929", "1930-1939", "1940-1949", "1950-1959", "1960-1969", "1970-1979"];
const showLimitToDecade = ref(false);
const limitDecade = ref("");
const showLimitToYear = ref(false);
const searchAllDecadeYears = ref(false);
const showLimitYear = ref(false);
const limitYears = ref([]);
const limitYear = ref("");
const undoHistory = ref([])
const selectedUndoAction = ref('')
let nextUndoActionId = 0
const ignoreAction = ref('');
const ignoreIcon = ref('');
const showReturnedStates = ref(false);
const showReturnedDecades = ref(false);
const showReturnedYears = ref(false);
const disableSearch = ref(true);
const loadingNextPage = ref(false);
const autoNextPage = ref(false);
const disablePrev = computed(() => {
  return (
    visiblePageNbr.value < 2 ||
    actionButtonText.value.length > 0 ||
    waitUpdateIgnored.value
  )
});
const disableNext = computed(() => {
  return (
    loadingNextPage.value ||
    visiblePageNbr.value === searchMaxPageNbr.value ||
    visiblePageNbr.value === searchReadPageNbr.value ||
    actionButtonText.value.length > 0 ||
    waitUpdateIgnored.value
  )
})
const disableUpdateIgnored = ref(true);
const waitUpdateIgnored = ref(false)
const actionButtonText = ref('')
const toggleNew = ref(true);
const toggleKnown = ref(false);
const toggleRelevant = ref(false);
const toggleIgnored = ref(false);
const toggleShowHidden = ref(false);
let currentSearchId = 0;
const searchPageSize = 25;
let searchAllCounts = reactive({
    nbrFound : 0,
    nbrNew: 0,
    nbrKnown: 0,
    nbrLessRelevant: 0,
    nbrIgnored: 0});
const searchMaxPageNbr = ref(0);
const searchReadPageNbr = ref(0);
let thisSearch = {searchId: 0,
        strSearchFields: '',
        strSearchTrove: ''}
const thisSearchId = ref('')
const thisSearchText = ref('')
const visiblePageNbr = ref(0);
const searchPageCounts = reactive({
    nbrShown: 0,
    nbrNew: 0,
    nbrKnown: 0,
    nbrKnownToStore: 0,
    nbrLessRelevant: 0,
    nbrToIgnore: 0,
    nbrIgnored: 0,
    nbrToUnignore: 0
});
const searchResults = ref([])
const searchCountState = ref([])
const searchCountDecade = ref([])
const searchCountYear = ref([])
let searchNextUrl = 'done'
var toDeleteSearchId = 0;
const showCheckDeleteSearch = ref(false);
// Page fully reviewed and saved, and the next page is available to show
const readyForAutoNext = computed(() =>
    autoNextPage.value &&
    !disableNext.value &&
    !waitUpdateIgnored.value &&
    disableUpdateIgnored.value &&
    searchPageCounts.nbrShown > 0 &&
    searchPageCounts.nbrShown === searchPageCounts.nbrKnown + searchPageCounts.nbrIgnored
)
watch(readyForAutoNext, (ready) => {
    if (!ready) return
    toast.info(`Auto Advancing to Page ${visiblePageNbr.value + 1}`)
    chgVisiblePage(1)
})
//
// Process saved searches for done = true and searchAllYears = false,
//  collate Search Fields, searchLimitYears
//  if there are 10 (covering a decade) then return the decade
const completedDecades = computed(() => {
    const decades = {};
    // Collate saved search limit years by decade (first three digits)
    for (const row of savedSearchesWithStats.value) {
        if (!row.done) continue;
        if (row.searchFields?.searchAllYears) continue;
        // console.log(`SearchTroveView/completedDecades: Processing row: %s`, JSON.stringify(row.searchFields));
        const searchString = JSON.stringify(row.searchFields, ['searchString', 'searchAllStates', 'searchLimitState', 'searchLimitDecade'])
        const year = row.searchFields.searchLimitYear;
        // console.log(`SearchTroveView/completedDecades: Processing SearchString:%s, Year: %s`, searchString, year);
        (decades[searchString] ??= new Set()).add(year);
        // console.log(
        // `SearchTroveView/completedDecades: Processing Decades:%o`,
        // Object.fromEntries(Object.entries(decades).map(([d, s]) => [d, [...s]]))
        // );
    }
    // Keep only decades covering all 10 years and format for display
    // console.log(`SearchTroveView/completedDecades: Decades before filtering: %o`, JSON.stringify(decades));
    return Object.entries(decades)
        .filter(([, years]) => years.size === 10)
        .map(([searchString]) => searchString);
});
// 
// Provide a buttton text to act on completed decades
function btnCompletedDecade(decadeSearch) {
    const searchFields = JSON.parse(decadeSearch);
    return `Combine ${searchFields.searchLimitDecade}0s\n"${searchFields.searchString}" Searches`;
}
// Combine the per-year saved searches covering this decade into one decade search, merging their results
async function searchCompletedDecade(decadeSearch) {
    const uiId = userData.getNextInteractionId()
    const searchFields = JSON.parse(decadeSearch);
    console.log(`SearchTroveView/searchCompletedDecade ${uiId} Combining searches for decade ${searchFields.searchLimitDecade}0s`);
    // Populate screen search fields with values from decadeSearch and invoke getSearch to get a single search object
    searchFor.value = searchFields.searchString;
    allStates.value = searchFields.searchAllStates;
    limitState.value = searchFields.searchAllStates ? '' : searchFields.searchLimitState;
    allYears.value = false;
    limitDecade.value = searchFields.searchLimitDecade;
    searchAllDecadeYears.value = true;
    showLimitToDecade.value = true;
    showLimitToYear.value = true;
    showLimitYear.value = false;
    limitYear.value = '';
    const thisDecadeSearch = getSearch();
    console.log(`SearchTroveView/searchCompletedDecade ${uiId} thisDecadeSearch: %o`, thisDecadeSearch);
    // Merge article results from all the year searches
    // Each search covers a single year, so no article can appear in more than one search - no de-duplication needed
    const decadeSearches = savedSearchesWithStats.value.filter(row => {
        if (!row.done) return false;
        if (row.searchFields?.searchAllYears) return false;
        const rowKey = JSON.stringify(row.searchFields, ['searchString', 'searchAllStates', 'searchLimitState', 'searchLimitDecade']);
        return rowKey === decadeSearch;
    });
    console.log(`SearchTroveView/searchCompletedDecade ${uiId} decadeSearches: %o`, decadeSearches);
    // Merge article results from all the year searches
    // Each search covers a single year, so no article can appear in more than one search - no de-duplication needed
    const mergedArticles = decadeSearches.flatMap(row => row.searchArticlesIdStatus ?? []);
    // extract from decadeSearches the searchId from each search
    const mergedSearchIds = decadeSearches.map(row => row.searchId);
    const savedDecadeSearch = {
        searchId: thisDecadeSearch.searchId,
        searchFields : thisDecadeSearch.strSearchFields,
        searchTotalFound: mergedArticles.length,
        searchArticlesIdStatus: mergedArticles
    }
    console.log(`SearchTroveView/searchCompletedDecade ${uiId} Saved Decade Search: %s %o %s %o Nbr articles:%s`,
    savedDecadeSearch.searchId, JSON.stringify(savedDecadeSearch.searchFields), savedDecadeSearch.searchTotalFound, 
    JSON.stringify(mergedSearchIds), savedDecadeSearch.searchArticlesIdStatus.length);
    //
    const options = {
        method: "post",
        mode: "cors",
        credentials: "include", // to send HTTP only cookies
        headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json'
        },
        //make sure to serialize your JSON body
        body: JSON.stringify({
            uiInteractionId: uiId,
            combinedDecadeSearch: savedDecadeSearch,
            deleteSearchIds: mergedSearchIds
        })
    };
    combiningDecade.value = decadeSearch;
    const data = await useDoFetch('Save Combined Search', "/searchTrove/saveCombinedSearch", options, uiId);
    if (typeof data == 'boolean') {
        // Error response - leave spinner active
        return;
    }
    // 200 response - clear spinner
    combiningDecade.value = '';
}
//
const savedSearchesWithStats = computed(() =>
    userData.savedSearches.map(search => {
        const stats = search.searchArticlesIdStatus?.reduce(
            (acc, item) => {    
                if (item.articleStatus === 'Known') acc.known++;
                if (item.articleStatus?.includes('Ignored')) acc.ignored++;
                return acc;
            },
            { known: 0, ignored: 0 }
        );
        const processed = stats.known + stats.ignored;
        return {
            ...search,
            knownCount: stats.known,
            ignoredCount: stats.ignored,
            processedCount: processed,
            remainingCount: search.searchTotalFound - processed,
            done: processed >= search.searchTotalFound,
            percentComplete:
                search.searchTotalFound > 0
                    ? Math.round((processed / search.searchTotalFound) * 100)
                    : 0
        };
    })
);
//
function sortBy(column) {
    const uiId = userData.getNextInteractionId()
    console.log(`SearchTroveView/sortBy ${uiId}`, column)
    if (sortColumn.value === column) {
        sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
    } else {
        sortColumn.value = column
        sortDirection.value = 'asc'
    }
}
//
function getSortIcon(column) {
    if (sortColumn.value !== column) {
        return 'bi bi-chevron-expand'
    }
    return sortDirection.value === 'asc'
        ? 'bi bi-chevron-up'
        : 'bi bi-chevron-down'
}
//
const sortedSearches = computed(() => {
    const rows = [...savedSearchesWithStats.value]
    rows.sort((a, b) => {
        let aVal = a[sortColumn.value]
        let bVal = b[sortColumn.value]
        if (aVal == null) return 1
        if (bVal == null) return -1
        // Handle dates
        if (['createdAt', 'searchDateTime'].includes(sortColumn.value)) {
            aVal = new Date(aVal)
            bVal = new Date(bVal)
            // console.log ("SearchTroveView/sortedSearches Dates:", sortColumn.value, aVal, bVal)
        } else {
            // console.log ("SearchTroveView/sortedSearches Other:", sortColumn.value, aVal, bVal)
            aVal = textSearchString(aVal)
            bVal = textSearchString(bVal)
        }
        if (aVal < bVal)
            return sortDirection.value === 'asc' ? -1 : 1
        if (aVal > bVal)
            return sortDirection.value === 'asc' ? 1 : -1
        return 0
    })
    return rows
})
//
const visibleRows = computed(() => {
  const startIndex = (visiblePageNbr.value - 1) * searchPageSize;
  const endIndex = startIndex + searchPageSize;
  return searchResults.value
    .slice(startIndex, endIndex)
    .filter(item => showResultRow(item.hidden, item.status));
});
//
function onSearchToggle(event) {
  showSearchToggle.value = event.target.open
  searchBlock.value = false
}
//
function onSavedSearchesToggle(event) {
  showSavedSearchesToggle.value = event.target.open
}
//
function checkSearchPhrase() {
    const uiId = userData.getNextInteractionId()
    console.log(`SearchTroveView/checkSearchPhrase ${uiId}`, searchPhrase.value);
    var isPhrase = false;
    if (searchFor.value.includes(' ')) {
        console.log(`SearchTroveView/checkSearchPhrase ${uiId} isPhrase`);
        isPhrase = true;
    }
    if (searchPhrase.value) {
        if (!(isPhrase)) {
            // need at least two words
            var words = searchFor.value.split(' ');
            if (words.length < 2) {
                alert('Need two or more words for Phase Search');
            } else {
                searchFor.value = '"' + searchFor.value + '"';
            }
        }
    } else {
        //remove "
        if (isPhrase) {
            var str = searchFor.value.replaceAll('"','');
            // console.log (str);
            searchFor.value = str;
        }
    }
    changeSearch()
}
//
function checkIfLimitState() {
    const uiId = userData.getNextInteractionId()
    console.log (`SearchTroveView/checkIfLimitState ${uiId} All States:`, allStates.value)
    if (allStates.value) {
        limitState.value = "";
    } else {
        limitState.value = "SA";
    }
    changeSearch()
}
//
function checkIfAllYears() {
    const uiId = userData.getNextInteractionId()
    console.log (`SearchTroveView/checkIfAllYears ${uiId} All Years:`, allYears.value)
    if (allYears.value) {
        limitDecade.value = "";
        showLimitToDecade.value = false;
        showLimitToYear.value = false;
        searchAllDecadeYears.value = false;
        showLimitYear.value = false;
        changeSearch()
        return
    } 
    showLimitToDecade.value = true;
    showLimitToYear.value = true;
    searchAllDecadeYears.value = true;
    limitDecade.value = "187";
    checkLimitDecade ()
    return
}
//
function checkLimitDecade () {
    const uiId = userData.getNextInteractionId()
    // Populate with years of decade
    console.log (`SearchTroveView/checkLimitDecade ${uiId} `, limitDecade.value)
    updateLimitYears()
    // limitYear.value = limitYears.value[0]
    console.log (`SearchTroveView/checkLimitDecade ${uiId} limitYears `, limitYears.value)
    searchAllDecadeYears.value = true;
    showLimitYear.value = false
    changeSearch()
}
//
function updateLimitYears() {
    limitYears.value = Array.from(
        { length: 10 },
        (_, i) => Number(`${limitDecade.value}${i}`)
    )
}
//
function checkLimitYear () {
    const uiId = userData.getNextInteractionId()
    console.log(`SearchTroveView/checkLimitYear ${uiId}`, searchAllDecadeYears.value)
    // Called when Include All Decade Years check box changes
    if (showLimitYear.value) {
        // Limit Years is displayed
        // So hide it
        showLimitYear.value = false
        // Clear limitYear
        limitYear.value = ''
        changeSearch()
    } else {
        // Limit Years is hidden
        // So show it
        showLimitYear.value = true
        // Need to select a year
        disableSearch.value = true;
    }
}
//
// rowsBefore entries retain the state needed to reverse one local action.
function saveAction (label, rowsBefore) {
    const id = String(++nextUndoActionId)
    const entry = { id, label: id + ". " + label, rowsBefore }
    undoHistory.value.push(entry)
    selectedUndoAction.value = entry.id
}
function undoSelectedActions () {
    const uiId = userData.getNextInteractionId()
    console.log(`SearchTroveView/undoSelectedActions ${uiId}`)
    if (waitUpdateIgnored.value) return
    const selectedIndex = undoHistory.value.findIndex(({ id }) => id === selectedUndoAction.value)
    if (selectedIndex === -1) return

    for (let historyIndex = undoHistory.value.length - 1; historyIndex >= selectedIndex; --historyIndex) {
        const entry = undoHistory.value[historyIndex]
        entry.rowsBefore.forEach(({ row, before }) => {
            if ('status' in before) row.status = before.status
            if ('hidden' in before) row.hidden = before.hidden
            if ('prevIgnoreStatus' in before) row.prevIgnoreStatus = before.prevIgnoreStatus
        })
    }
    undoHistory.value.splice(selectedIndex)
    selectedUndoAction.value = undoHistory.value.length
        ? undoHistory.value[undoHistory.value.length - 1].id
        : ''
    countSearchResults()
    updateActionButton()
}
// On clicking the hide row icon - flip  hidden flag
function hideRowClick(rowNbr) {
    const uiId = userData.getNextInteractionId()
    if (waitUpdateIgnored.value) return
    const row = searchResults.value[rowNbr - 1]
    console.log (`SearchTroveView/hideRowClick ${uiId} Row Nbr:%s, hidden:%s`, rowNbr, row.hidden);
    saveAction(row.hidden ? "Show row " + row.rowNbr : "Hide row " + row.rowNbr,
        [{ row, before: { hidden: row.hidden } }])
    row.hidden = !row.hidden
}
//
function addedListClick(rowNbr) {
    if (waitUpdateIgnored.value) return
    const row = searchResults.value[rowNbr - 1]
    const duplicatesToIgnore = duplicateSetRows(row)
        .filter(duplicate => duplicate !== row && nextIgnoreStatus(duplicate) === 'IgnoreArticle')
    const rowsBefore = [
        { row, before: { status: row.status } },
        ...duplicatesToIgnore.map(duplicate => ({
            row: duplicate,
            before: { status: duplicate.status, prevIgnoreStatus: duplicate.prevIgnoreStatus }
        }))
    ]
    const actionLabel = "Mark row " + row.rowNbr + " known"
        + (duplicatesToIgnore.length
            ? " and ignore " + duplicatesToIgnore.length + " duplicate"
                + (duplicatesToIgnore.length === 1 ? "" : "s")
            : "")
    saveAction(actionLabel, rowsBefore)
    row.status = 'KnownToStore';
    duplicatesToIgnore.forEach(duplicate => {
        duplicate.prevIgnoreStatus = duplicate.status
        setIgnoreStatus(duplicate, 'IgnoreArticle')
    })
    closeTroveTabs(duplicatesToIgnore)
    countSearchResults()
    updateActionButton()
}
// On clicking the ignore row
// New / AQIgnored / GIgnored => IgnoreArticle => Remove from TO Ignore (back to previous status)
//                                             => OR Save => QIgnored
// QIgnored => UnignoreArticle => changed mind => QIgnored
// The same action is applied to the whole set of duplicate articles
function setIgnoreStatus(row, status) {
    if (row.status === 'IgnoreArticle') --searchPageCounts.nbrToIgnore;
    if (row.status === 'UnignoreArticle') --searchPageCounts.nbrToUnignore;
    if (status === 'IgnoreArticle') ++searchPageCounts.nbrToIgnore;
    if (status === 'UnignoreArticle') ++searchPageCounts.nbrToUnignore;
    row.status = status;
}
function nextIgnoreStatus(row) {
    switch (row.status) {
        case 'QIgnored': return 'UnignoreArticle'; // Is in DB IgnoredArticles List - Unignore It
        case 'UnignoreArticle': return 'QIgnored'; // Was to be Unignored - changed mind
        case 'IgnoreArticle': return row.prevIgnoreStatus ?? 'New'; // Was set to be QIgnored - changed mind
        default: return 'IgnoreArticle'; // New, AQIgnored or GIgnored - Now to be QIgnored
    }
}
// Rows only change together if they take the same kind of step
function ignoreStepKind(row) {
    return row.status === 'IgnoreArticle' ? 'revert' : nextIgnoreStatus(row);
}
function ignoreArticleClick(rowNbr) {
    const uiId = userData.getNextInteractionId()
    if (waitUpdateIgnored.value) return
    const clicked = searchResults.value[rowNbr - 1];
    console.log (`SearchTroveView/ignoreArticleClick ${uiId} idx:%s, row:%s`, rowNbr, JSON.stringify(clicked));
    const kind = ignoreStepKind(clicked);
    const rows = duplicateSetRows(clicked)
        .filter(r => r.status !== 'Known' && r.status !== 'KnownToStore' && ignoreStepKind(r) === kind);
    const actionLabel = kind === 'IgnoreArticle' ? 'Ignore'
        : kind === 'revert' ? 'Restore'
        : kind === 'UnignoreArticle' ? 'Unignore'
        : 'Cancel unignore';
    saveAction(actionLabel + " " + rows.length + (rows.length === 1 ? " article" : " articles")
        + " (row " + clicked.rowNbr + ")",
        rows.map(row => ({ row, before: { status: row.status, prevIgnoreStatus: row.prevIgnoreStatus } })))
    if (kind === 'IgnoreArticle') closeTroveTabs(rows);
    rows.forEach(row => {
        const next = nextIgnoreStatus(row);
        if (next === 'IgnoreArticle') row.prevIgnoreStatus = row.status;
        setIgnoreStatus(row, next);
    });
    switch (clicked.status) {
        case 'IgnoreArticle':
            ignoreAction.value = "Remove from TO Ignore List";
            ignoreIcon.value = "bi bi-file-earmark-arrow-up";
            break;
        case 'QIgnored':
        case 'UnignoreArticle':
            ignoreAction.value = "UnIgnore";
            ignoreIcon.value = "bi bi-file-earmark-arrow-up";
            break;
        default:
            ignoreAction.value = "Add to Ignore List";
            ignoreIcon.value = "bi bi-file-earmark-arrow-down";
    }
    updateActionButton() 
}
//
function updateActionButton() {
    const nbrToIgnore = searchResults.value.filter(row => row.status === 'IgnoreArticle').length
    const nbrToUnignore = searchResults.value.filter(row => row.status === 'UnignoreArticle').length
    const nbrKnownToStore = searchResults.value.filter(row => row.status === 'KnownToStore').length
    if ((nbrToIgnore > 0) || (nbrToUnignore > 0) || (nbrKnownToStore > 0)) {
        actionButtonText.value = "Save "
        if (nbrToIgnore > 0) actionButtonText.value += nbrToIgnore + " Ignored "
        if (nbrToUnignore > 0) actionButtonText.value += nbrToUnignore + " Unignore"
        if (nbrKnownToStore > 0) actionButtonText.value += nbrKnownToStore + " Known to Store"
        actionButtonText.value += " Articles"
        disableUpdateIgnored.value = false;
    } else {
        actionButtonText.value = ''
        disableUpdateIgnored.value = true;
    }
}
//
function getSearch() {
    visiblePageNbr.value = 0
    searchMaxPageNbr.value = 0
    const aSearch = {
        searchId: 0,
        strInSearchWords: searchFor.value,
        strSearchFields: '',
        strSearchTrove: ''}
    // Generate String of in Search details for saving in NEO4J
    const inSearch = {
        searchString: searchFor.value,
        searchAllStates: allStates.value,
        searchLimitState: '',
        searchAllYears: allYears.value,
        searchLimitDecade: '',
        searchAllDecadeYears: searchAllDecadeYears.value,
        searchLimitYear: ''
    }
    if (!inSearch.searchAllStates) {
        inSearch.searchLimitState = limitState.value;
    }
    if (!inSearch.searchAllYears) {
        inSearch.searchLimitDecade = limitDecade.value;
        if (!inSearch.searchAllDecadeYears) inSearch.searchLimitYear = limitYear.value;
    }
    aSearch.strSearchFields = JSON.stringify(inSearch);
    // Generate Trove Search String
    aSearch.strSearchTrove = encodeURI(inSearch.searchString);
    if (!(inSearch.searchAllStates)) {
        const arrayStateCode = ['ACT','NSW', 'NT', 'QLD', 'SA', 'TAS', 'VIC', 'WA'];
        const arrayStateLimit = ['&l-state=Australia%20Capital%20Territory', '&l-state=New%20South%20Wales',
        '&l-state=Northern%20Territory', '&l-state=Queensland', '&l-state=South%20Australia', '&l-state=Tasmania',
        '&l-state=Victoria', '&l-state=Western%20Australia'];
        const indexState = arrayStateCode.indexOf(inSearch.searchLimitState);
        aSearch.strSearchTrove += arrayStateLimit[indexState];
    }
    if (!(inSearch.searchAllYears)) {
        aSearch.strSearchTrove += '&l-decade=' + inSearch.searchLimitDecade;
        // Limit by Year
        if (inSearch.searchLimitYear > '') {
            aSearch.strSearchTrove += '&l-year=' + inSearch.searchLimitYear;
        }
    }
    // Generate SearchId
    var strFields = JSON.stringify(aSearch);
    [...strFields].forEach((aChar, index) => {
        aSearch.searchId = aSearch.searchId + (aChar.codePointAt(0) * index)
    });
    // console.log (`SearchTroveView/getSearch %s strSearchFields:%s `, strFields.length, strFields)
    return aSearch;
}
//
function textSearchString (searchFields) {
    // console.log (`SearchTroveView/textSearchString In:%s`, searchFields)
    // const savedSearchFields = JSON.parse(searchFields);
    // console.log (`SearchTroveView/textSearchString Fields:%s`, JSON.stringify(searchFields));
    let textSearch = searchFields.searchString;
    textSearch += searchFields.searchAllStates ? ' (All States)' : ` (State:${searchFields.searchLimitState})`;
    if (searchFields.searchAllYears) {
        textSearch += ' (All Years)' 
    } else {
        textSearch += !searchFields.searchAllDecadeYears ? ` (Year:${searchFields.searchLimitYear})` : ' (Limited to Decade:' + searchFields.searchLimitDecade + '0s)';
    }
    // console.log (`SearchTroveView/textSearchString Out:%s`, textSearch) 
    return textSearch;
}
//
function textSearchDate (searchDateTime) {
    return new Date(searchDateTime).toLocaleString("en-GB", {
        hour: "2-digit",
        minute: "2-digit",
        day: "2-digit",
        month: "short",
        year: "2-digit",
        hour12: false,
    }).replace(",", "")
}
//
function loadSavedSearch(searchFields) {
    const uiId = userData.getNextInteractionId()
    // const savedSearchFields = JSON.parse(searchFields);
    console.log (`SearchTroveView/loadSavedSearch ${uiId} %s`, JSON.stringify(searchFields));
    searchFor.value = searchFields.searchString;
    allStates.value = searchFields.searchAllStates;
    limitState.value = searchFields.searchLimitState;
    allYears.value = searchFields.searchAllYears;
    showLimitToDecade.value = !searchFields.searchAllYears;
    limitDecade.value = searchFields.searchLimitDecade;
    searchAllDecadeYears.value = searchFields.searchAllDecadeYears;
    if ((searchAllDecadeYears.value) || (searchFields.searchLimitYear > 0)) {
        updateLimitYears()
        showLimitToYear.value = true;
        showLimitYear.value = true;
     } else {
        showLimitToYear.value = false;
    }
    limitYear.value = searchFields.searchLimitYear;
    showSearchToggle.value = true;
    // close the details section
    showSavedSearchesToggle.value = false;
    changeSearch()
}
//
function checkDeleteSavedSearch (searchId) {
    const uiId = userData.getNextInteractionId()
    console.log (`SearchTroveView/checkDeleteSavedSearch ${uiId} Check Delete %s`, searchId);
    toDeleteSearchId = searchId;
    showCheckDeleteSearch.value = true;
}
//
function deleteSavedSearch() {
    const uiId = userData.getNextInteractionId()
    showCheckDeleteSearch.value = false;
    console.log (`SearchTroveView/deleteSavedSearch ${uiId} Check Delete %s`, toDeleteSearchId);
    const options = {
        method: "delete",
        mode: "cors",
        credentials: "include", // to send HTTP only cookies
        headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json'
        },
        //make sure to serialize your JSON body
        body: JSON.stringify({
            uiInteractionId: uiId,
            searchId: toDeleteSearchId})
    };
    useDoFetch('Delete Search', "/searchTrove/deleteSavedSearch", options, uiId)
}
//
function changeSearchText() {
    const uiId = userData.getNextInteractionId()
    // Save for later to reset the keyup.once
    console.log (`SearchTroveView/changeSearchText ${uiId} searchFor.length`, searchFor.value.length)
    if ((searchFor.value.length > 4) && (disableSearch.value)) {
        changeSearch();
    }
}
// Has user changed the search
function changeSearch() {
    //
    thisSearch = getSearch();
    // console.log (`Check Same Search %s %s`, thisSearch.searchId, currentSearchId);
    if (thisSearch.searchId != currentSearchId) {
        disableSearch.value = false;
    } else {
        disableSearch.value = true;
    }
}
//
function countSearchResults() {
    // Get counts
    searchCountState.value = [];
    searchCountDecade.value = [];
    searchCountYear.value = [];
    searchAllCounts.nbrNew = 0;
    searchAllCounts.nbrKnown = 0;
    searchAllCounts.nbrIgnored = 0;
    searchAllCounts.nbrLessRelevant = 0;
    searchPageCounts.nbrShown = 0;
    searchPageCounts.nbrNew = 0;
    searchPageCounts.nbrKnown = 0;
    searchPageCounts.nbrIgnored = 0;
    searchPageCounts.nbrToIgnore = 0;
    searchPageCounts.nbrToUnignore = 0;
    searchPageCounts.nbrKnownToStore = 0;
    searchPageCounts.nbrLessRelevant = 0;
    const start = (visiblePageNbr.value -1) * searchPageSize;
    const end = start + searchPageSize;
    searchResults.value.forEach((element, index) => {
        var onPage = index >= start && index < end;
        if (onPage) ++searchPageCounts.nbrShown;
        //
        switch (element.status) {
            case 'Known':
            case 'KnownToStore':
                if (onPage) {
                    ++searchPageCounts.nbrKnown;
                    if (element.status === 'KnownToStore') ++searchPageCounts.nbrKnownToStore;
                }
                ++searchAllCounts.nbrKnown;
                break;
            case 'GIgnored':
            case 'QIgnored':
            case 'AQIgnored':
                if (onPage) ++searchPageCounts.nbrIgnored;
                ++searchAllCounts.nbrIgnored;
                break;
            case 'IgnoreArticle':
                if (onPage) {
                    ++searchPageCounts.nbrIgnored;
                    ++searchPageCounts.nbrToIgnore;
                }
                ++searchAllCounts.nbrIgnored;
                break;
            case 'UnignoreArticle':
                if (onPage) ++searchPageCounts.nbrToUnignore;
                if (onPage) ++searchPageCounts.nbrNew;
                ++searchAllCounts.nbrNew;
                break;
            case 'LowRelevance':
                if (onPage) ++searchPageCounts.nbrLessRelevant;
                ++searchAllCounts.nbrLessRelevant;
                break;
            default:
                // Setup for Show New
                if (onPage) ++searchPageCounts.nbrNew;
                ++searchAllCounts.nbrNew;
        }
        //
        var stateIndex = searchCountState.value.findIndex(item => item.label == element.state);
        if (stateIndex == -1) { // Sort Insert
            var newState = {
                label: element.state,
                nbrFound: 0
            };
            stateIndex = 0;
            var listLen = searchCountState.value.length;
            if (listLen > 0) {
                while (searchCountState.value[stateIndex].label < element.state) {
                    ++stateIndex;
                    if (stateIndex == listLen) {
                        break;
                    }
                }
                searchCountState.value.splice(stateIndex, 0, newState);
            } else {
                searchCountState.value.push(newState);
            }
        }
        ++searchCountState.value[stateIndex].nbrFound;
        //
        var resDecade = element.date.slice(0, 3);
        var decadeIndex = searchCountDecade.value.findIndex(item => item.label == resDecade);
        if (decadeIndex == -1) { // Sort Insert
            var newDecade = {
                label: resDecade,
                nbrFound: 0,
                arrayYear: []
            };
            decadeIndex = 0;
            var listLen = searchCountDecade.value.length;
            if (listLen > 0) {
                while (searchCountDecade.value[decadeIndex].label < resDecade) {
                    ++decadeIndex;
                    if (decadeIndex == listLen) {
                        break;
                    }
                }
                searchCountDecade.value.splice(decadeIndex, 0, newDecade);
            } else {
                searchCountDecade.value.push(newDecade);
            }
        }
        ++searchCountDecade.value[decadeIndex].nbrFound;
        //
        // Only Count Years if a Decade Limit has been done
        if (!(allYears.value)) {
            var resYear = element.date.slice(0, 4);
            var yearIndex = searchCountYear.value.findIndex(item => item.label == resYear);
            if (yearIndex == -1) { // Sort Insert
                var newYear = {
                    label: resYear,
                    nbrFound: 0
                };
                yearIndex = 0;
                var listLen = searchCountYear.value.length;
                if (listLen > 0) {
                    while (searchCountYear.value[yearIndex].label < resYear) {
                        ++yearIndex;
                        if (yearIndex == listLen) {
                            break;
                        }
                    }
                    searchCountYear.value.splice(yearIndex, 0, newYear);
                } else {
                    searchCountYear.value.push(newYear);
                }
            }
            ++searchCountYear.value[yearIndex].nbrFound;
        }
        // Check for Duplicate Article Id in search result
        // Shouldn't happen ??
        const duplicated = searchResults.value.filter((r) => r.id === element.id);
        if (duplicated.length > 1) {
            console.log (`SearchTroveView/countSearchResults Duplicated Search Results:`, JSON.stringify(duplicated))
        }
    });
    //
    if (searchCountState.value.length > 1) {
        showReturnedStates.value = true;
    } else {
        showReturnedStates.value = false;
    }
    if (searchCountDecade.value.length > 1) {
        showReturnedDecades.value = true;
    } else {
        showReturnedDecades.value = false;
    }
    // If there is a search result with a decade limit
    // then there should be Year Counts
    if (searchCountYear.value.length > 1) {
        showReturnedYears.value = true;
    } else {
        showReturnedYears.value = false;
    }
    //
    loading.value = false;
    //
    if (searchAllCounts.nbrFound === (searchAllCounts.nbrKnown + searchAllCounts.nbrIgnored)) {
        // console.log(`SearchTroveView/countSearchResults: completedDecades:%o`, JSON.stringify(completedDecades.value));
        if (completedDecades.value.length > 0) {
            console.log(`SearchTroveView/countSearchResults: All decades completed.`);
        }
    }
}
//
function showResultRow(hidden, status) {
    if (hidden) {
        if (toggleShowHidden.value) return true
        return false
    }
    // console.log ('showResult:', JSON.stringify(status))
    switch (status) {
        case 'Known':
        case 'KnownToStore':
            if (toggleKnown.value) {
                return true;
            } else {
                return false;
            }
            break;
        case 'GIgnored':
        case 'QIgnored':
        case 'AQIgnored':
        case 'IgnoreArticle':
            if (toggleIgnored.value) {
                return true;
            } else {
                return false;
            }
            break;
        case 'LowRelevance':
            if (toggleRelevant.value) {
                return true;
            } else {
                return false;
            }
            break;
        default:
            // Setup for Show New
            if (toggleNew.value) {
                return true;
            } else {
                return false;
            }
    }
}
//
function haveListLink(listId) {
    let haveLink = userData.userListsReady
    if (listId > 0) {
        const idxList = userData.userLists.findIndex((item) => item.TroveListId == Number(listId));
        if ((idxList > -1) && (userData.userLists[idxList].TroveListItemCount == 0)) haveLink = false;
        if (userData.userDuplicateListIds.indexOf(Number(listId)) > -1) haveLink = false; // Disable Link if it is the list holding duplicate article
    }
    return haveLink
}
//
function showStatus(status) {
    // Setup for Show Known-KnownToStore / GIgnored / QIgnored / AQIgnored/ New
    switch (status) {
        case 'Duplicate':
            return "Duplicate";
        case 'Known':
        case 'KnownToStore':
            return "Known";
        case 'QIgnored':
            return "Ignored (This Query)";
        case 'AQIgnored':
            return "Ignored (Another Query)";
        case 'GIgnored':
            return "Ignored (General)";
        case 'IgnoreArticle':
            return "TO Ignore";
        case 'LowRelevance':
            return "Low Relevance";
        default:
            return "No";
    }
}
//
function getIgnoreUI(status) {
  // return null when the ignore action should not be shown
  switch (status) {
    case 'Known':
    case 'KnownToStore':
      return null;
    case 'QIgnored':
    case 'GIgnored':
      return {
        filler: ' - ',
        action: '<u>U</u>nIgnore',
        icon: 'bi bi-file-earmark-arrow-up',
      };
    case 'IgnoreArticle':
      return {
        filler: ' - ',
        action: '<u>U</u>nlink from TO Ignore List',
        icon: 'bi bi-file-earmark-arrow-up',
      };
    case 'UnignoreArticle':
      // optional: if you want a UI state for this
      return {
        filler: ' - ',
        action: '<u>U</u>nIgnore',
        icon: 'bi bi-file-earmark-arrow-up',
      };
    default:
      return {
        filler: ' - ',
        action: '<u>I</u>nclude in This Query <u>I</u>gnore List',
        icon: 'bi bi-file-earmark-arrow-down',
      };
  }
}
//
function getHideUI(hidden) {
    if (hidden) {
        return {
            action: '<u>S</u>how Row',
            icon: 'bi bi-toggle-on',
        };
    }
    return {
        action: '<u>H</u>ide Row',
        icon: 'bi bi-toggle-off',
    };
}
//
function getAddListUI(status) {
    if ((status === 'New') || (status === 'LowRelevance')) {
        return {
            filler: ' - ',
            action: '<u>A</u>dded To List',
            icon: 'bi bi-building-add',
        };
    }
    // return null when the Add to List action should not be shown
    return null;
}
//
function foundCount(which, countInfo, last) {
    // console.log ('foundCount', which, countInfo, last)
    let foundCountOut = '';
    if (countInfo.nbrFound > 0) {
        foundCountOut = ((which == 'D') ? countInfo.label + '0-' + countInfo.label + '9' + ' (' + countInfo.nbrFound + ')' : countInfo.label + ' (' + countInfo.nbrFound + ')');
        if (last > 0) {
            foundCountOut += ' -';
        }
    }
    return foundCountOut
}
//
const duplicatedOfIds = computed(() => new Set(
    searchResults.value
        .filter(r => r.duplicateOfId && r.articleMatch < 50)
        .map(r => String(r.duplicateOfId))
));
// Escapes the text and bolds every occurrence of the first word of the searched string
function boldFirstSearchWord(text) {
    const escapeHtml = s => s.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    const safe = escapeHtml(text ?? '');
    const searched = /String:(.*?)(?:, Limited to|$)/.exec(thisSearchText.value)?.[1] ?? '';
    const firstWord = searched.replace(/["']/g, ' ').trim().split(/\s+/)[0];
    if (!firstWord) return safe;
    const pattern = escapeHtml(firstWord).replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
    return safe.replace(new RegExp(pattern, 'gi'), '<b>$&</b>');
}
//
function identifyDuplicateColour(articleMatch, articleId) {
    if (articleMatch < 50) return "Wheat"// Article within 6 days of previous and close match
    // If articleId matches duplicateOfId in any other row, highlight it light orange
    if (duplicatedOfIds.value.has(String(articleId))) return "#FFB366";
    return "transparent";
}
// The original article plus every row flagged as a duplicate of it
function duplicateSetRows(row) {
    const originalId = (row.duplicateOfId && row.articleMatch < 50) ? String(row.duplicateOfId) : String(row.id);
    return searchResults.value.filter(r =>
        String(r.id) === originalId ||
        (r.duplicateOfId && r.articleMatch < 50 && String(r.duplicateOfId) === originalId)
    );
}
// Trove tabs opened from this page, by article id (a page can only close tabs it opened)
const openTroveTabs = new Map();
function openTroveTab(r) {
    const tab = window.open(r.troveUrl, '_blank');
    if (tab) openTroveTabs.set(String(r.id), tab);
    return tab;
}
function closeTroveTabs(rows) {
    rows.forEach(r => {
        const tab = openTroveTabs.get(String(r.id));
        if (tab && !tab.closed) tab.close();
        openTroveTabs.delete(String(r.id));
    });
}
// Opens the Trove links of the row's duplicates, then the row's own link last so that tab is focused
function openTroveLinks(row) {
    const others = duplicateSetRows(row).filter(r => r.id !== row.id);
    others.forEach(openTroveTab);
    openTroveTab(row)?.focus();
}
// Ids of rows flagged as duplicates of the given article
function identifyFollowingDuplicate(articleId) {
    return searchResults.value
        .filter(r => r.duplicateOfId && r.articleMatch < 50 && String(r.duplicateOfId) === String(articleId))
        .map(r => r.id);
}
function identifyDuplicate(articleMatch) {
    if (articleMatch < 50) return true// Article within 6 days of previous and close match
    return false;
}
//
// One EventSource per search, reused for the nextPage requests of that search
let searchSource = null;
let searchSourceName = '';
let searchLoadingInterval = null;
let awaitingFirstBatch = false;
function closeSearchSource() {
    if (searchSource) searchSource.close();
    searchSource = null;
    searchSourceName = '';
}
function waitSearch(started, uiId) {
    clearInterval(searchLoadingInterval);
    searchLoadingInterval = setInterval(function () {
        loadingText.value += '.';
    }, 500);
    const mySearchId = currentSearchId
    if (!!window.EventSource) {
        var searchName = userData.troveDetails.troveUserId + ':searchNbr' + thisSearch.searchId;
        if (started) awaitingFirstBatch = true;
        if (searchSource && searchSourceName === searchName && searchSource.readyState !== EventSource.CLOSED) return;
        closeSearchSource();
        var streamName = import.meta.env.VITE_SERVER_URL + '/streamTrove/loadSearch/' + searchName+ '?uiInteractionId=' + uiId;
        // console.log(streamName);
        var source = new EventSource(streamName, { withCredentials: true });
        searchSource = source;
        searchSourceName = searchName;
        source.addEventListener(searchName, function (e) {
            if (mySearchId !== currentSearchId) { source.close(); return; }
            clearInterval(searchLoadingInterval);
            loadingNextPage.value = false;
            var returnData = JSON.parse(e.data);
            const eventUiId = returnData.finalInteractionId || uiId;
            if (!returnData.finalInteractionId && uiId) {
                console.warn(`SearchTroveView/waitSearch No finalInteractionId in event; using stream-open ID ${uiId}`);
            }
            console.log(`SearchTroveView/waitSearch ${eventUiId} Return Started:%s, SearchId: %s, NumberReturned:%s`, awaitingFirstBatch, returnData.searchId, returnData.searchResults.length);
            thisSearchId.value = returnData.searchId;
            const results = returnData.searchResults.map(item => ({...item, hidden: false}));
            searchNextUrl = returnData.searchNextUrl
            if (awaitingFirstBatch){
                searchAllCounts.nbrFound = returnData.searchTotalFound;
                searchMaxPageNbr.value = Math.ceil(searchAllCounts.nbrFound / searchPageSize);
                searchReadPageNbr.value = 1;
                // searchResults.value = [...results];
                searchResults.value = results.map((item, index) => ({
                    ...item,
                    rowNbr: index + 1,
                    hidden: false,
                }));
                undoHistory.value = [];
                selectedUndoAction.value = '';
                nextUndoActionId = 0;
                actionButtonText.value = '';
                disableUpdateIgnored.value = true;
                awaitingFirstBatch = false;
            } else {
                // searchResults.value.push(...results);
                const base = searchResults.value.length;
                searchResults.value.push(...results.map((item, index) => ({
                    ...item,
                    rowNbr: base + index + 1,
                    hidden: false,
                })));
                ++searchReadPageNbr.value
            }
            // Determine the initial number of pages to read and set the visible page accordingly
            const initialPagesToRead = Math.min(2, Math.max(1, searchMaxPageNbr.value));
            const initialBatchesDone = searchReadPageNbr.value >= initialPagesToRead || searchNextUrl == 'done' || returnData.searchNbrPages == 0;
            if (visiblePageNbr.value === 0 && initialBatchesDone) {
                chgVisiblePage(1);
            }
            //
            if ((returnData.searchNbrPages == 0) || (searchNextUrl == 'done')){
                console.log(`SearchTroveView/waitSearch ${eventUiId} source closed:%s`, streamName);
                source.close();
                if (searchSource === source) closeSearchSource();
            }
            console.log(`SearchTroveView/waitSearch ${eventUiId} searchNextUrl:%s`, searchNextUrl);
            countSearchResults();
        }, false);
        source.addEventListener('error', function (e) {
            if (mySearchId !== currentSearchId) { source.close(); return; }
            if (e.target.readyState == EventSource.CLOSED) {
                clearInterval(searchLoadingInterval);
                loadingNextPage.value = false;
                console.log(`SearchTroveView/waitSearch ${uiId} Disconnected`);
            }
            else if (e.target.readyState == EventSource.CONNECTING) {
                console.log(`SearchTroveView/waitSearch ${uiId} Connecting...`);
            }
        }, false);
    } else {
        console.log(`SearchTroveView/waitSearch ${uiId} Your browser doesn't support SSE`)
    }
}
//
function postSearch() {
    const uiId = userData.getNextInteractionId()
    if (waitUpdateIgnored.value) return
    //
    searchNextUrl = 'done';
    loadingNextPage.value = false;
    thisSearch = getSearch();
    thisSearchText.value = ` String:${searchFor.value}`
    if (!allStates.value) thisSearchText.value += `, Limited to State:${limitState.value}`
    if (!allYears.value) thisSearchText.value += `, Limited to Decade:${limitDecade.value}`
    if (!searchAllDecadeYears.value) thisSearchText.value += `, Limited to Year:${limitYear.value}`
    currentSearchId = thisSearch.searchId
    //
    thisSearch.uiInteractionId = uiId
    //
    disableSearch.value = true;
    disableUpdateIgnored.value = true;
    showSavedSearchesToggle.value = false;
    showSearchToggle.value = false;
    loading.value = true;
    loadingText.value = "Loading Search Results ";
    //
    console.log(`SearchTroveView/postSearch ${uiId}`, JSON.stringify(thisSearch));
    const options = {
        method: "post",
        mode: "cors",
        credentials: "include", // to send HTTP only cookies
        headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json'
        },
        //make sure to serialize your JSON body
        body: JSON.stringify(thisSearch)
    };
    // console.log(options);
    useDoFetch('Search', "/searchTrove/", options, uiId)
    waitSearch(true, uiId);
}
//
function chgVisiblePage(by) {
    const uiId = userData.getNextInteractionId()
    if (actionButtonText.value.length > 0 || waitUpdateIgnored.value) return;
    if (by === 1 && loadingNextPage.value) return;
    visiblePageNbr.value = Math.min(
        searchMaxPageNbr.value,
        Math.max(1, visiblePageNbr.value + by)
    );
    countSearchResults();
    console.log (`SearchTroveView/chgVisiblePage ${uiId} by:%s now:%s`, by, visiblePageNbr.value)
        // Check if Next Page + 1 needs to be read
    if ((by == 1) && (searchNextUrl != 'done') && (((visiblePageNbr.value + 1) * searchPageSize) > searchResults.value.length)) {
        loadingNextPage.value = true;
        const nextPage = {
            searchId: currentSearchId,
            strInSearchWords: searchFor.value,
            strSearchTrove: searchNextUrl,
            uiInteractionId: uiId
        }
        // console.log(`chgVisiblePage Post this Search:%s`, JSON.stringify(nextPage));
        const options = {
            method: "post",
            mode: "cors",
            credentials: "include", // to send HTTP only cookies
            headers: {
                'Accept': 'application/json',
                'Content-Type': 'application/json'
            },
            //make sure to serialize your JSON body
            body: JSON.stringify(nextPage)
        };
        // console.log(options);
        useDoFetch('Search', "/searchTrove/nextPage", options, uiId)
        waitSearch(false, uiId);
    }
}
//
function openList(listLink) {
    const uiId = userData.getNextInteractionId()
    console.log(`SearchTroveView/openList ${uiId} `, listLink)
    navStore.listId = listLink;
    router.push({ name: 'userListPage' });
}
//
function waitStoredArticles(uiId) {
    if (!!window.EventSource) {
        const sseName = userData.troveDetails.troveUserId + ':storedArticles';
        var streamName = import.meta.env.VITE_SERVER_URL + '/streamTrove/searchStoredArticles/' + sseName;
        var source = new EventSource(streamName, { withCredentials: true });
        source.addEventListener(sseName, function (e) {
            var returnData = JSON.parse(e.data);
            const eventUiId = returnData.finalInteractionId || uiId;
            if (!returnData.finalInteractionId && uiId) {
                console.warn(`SearchTroveView/waitStoredArticles No finalInteractionId in event; using stream-open ID ${uiId}`);
            }
            console.log(`SearchTroveView/waitStoredArticles ${eventUiId} source closed:%s`, streamName);
            source.close();
            console.log(`SearchTroveView/waitStoredArticles ${eventUiId} Return NumberReturned:%s`, returnData.storedArticlesResults.length);
            for (const item of returnData.storedArticlesResults) {
                const idx = searchResults.value.findIndex((el) => el.id === item.articleId);
                if (idx == -1) {
                    console.log(`SearchTroveView/waitStoredArticles ${eventUiId} ArticleId:%s not found in searchResults`, item.articleId);
                    continue
                }
                if (item.listId != null) {
                    const idxList = userData.userLists.findIndex((list) => list.TroveListId == item.listId);
                    const knownLists = searchResults.value[idx].knownLists;
                    const knownListIdx = knownLists.findIndex((list) => list.listId == item.listId);
                    const viewedIndex = knownListIdx === -1
                        ? userData.viewedArticles.findIndex((article) =>
                            article.ViewedArticleListId == item.listId &&
                            article.ViewedArticleId == item.articleId)
                        : knownLists[knownListIdx].viewedIndex;
                    const knownList = {
                        listId: item.listId,
                        listName: userData.userLists[idxList].TroveListName,
                        viewedIndex
                    };
                    if (knownListIdx === -1) {
                        knownLists.push(knownList);
                    } else {
                        knownLists.splice(knownListIdx, 1, knownList);
                    }
                    console.log(`SearchTroveView/waitStoredArticles ${eventUiId} ArticleId:%s ListId:%s Name:%s`, item.articleId, item.listId, knownList.listName);
                }
            }
            //
        }, false);
        source.addEventListener('error', function (e) {
            if (e.target.readyState == EventSource.CLOSED) {
                console.log(`SearchTroveView/waitStoredArticles ${uiId} Disconnected`);
            }
            else if (e.target.readyState == EventSource.CONNECTING) {
                console.log(`SearchTroveView/waitStoredArticles ${uiId} Connecting...`);
            }
        }, false);
    } else {
        console.log(`SearchTroveView/waitStoredArticles ${uiId} Your browser doesn't support SSE`)
    }
}
//  Post array of Actioned Article Id's
async function updateActionedArticles() {
    const uiId = userData.getNextInteractionId()
    if (waitUpdateIgnored.value) return
    const changedRows = [];
    let setupStoredArticleSSE = false;
    searchResults.value.forEach((row) => {
        let action = '';
        if (row.status === 'IgnoreArticle') action = 'addIgnore';
        if (row.status === 'UnignoreArticle') action = 'removeIgnore';
        if (row.status === 'KnownToStore') {
            action = 'storeArticle';
            setupStoredArticleSSE = true;
        }
        if (action) changedRows.push({ row, action });
    });
    const actionedArticles = {
        uiInteractionId: uiId,
        searchId: currentSearchId,
        actionedArticlesInfo: changedRows.map(({ row, action }) => ({ id: row.id, action }))
    };
    if (changedRows.length === 0) return;
    // console.log(`SearchTroveView/updateActionedArticles ${uiId} clicked Save Article actions:%s`, JSON.stringify(actionedArticles));
    //
    const options = {
        method: "post",
        mode: "cors",
        credentials: "include", // to send HTTP only cookies
        headers: {
            'Accept': 'application/json',
            'Content-Type': 'application/json'
        },
        //make sure to serialize your JSON body
        body: JSON.stringify(actionedArticles)
    };
    const savedSearch = userData.savedSearches.find(search => search.searchId == currentSearchId);
    let stopWaitingForSavedSearch;
    const savedSearchUpdated = new Promise((resolve) => {
        stopWaitingForSavedSearch = watch(
            () => userData.savedSearches.find(search => search.searchId == currentSearchId),
            (updatedSearch) => {
                if (!updatedSearch || updatedSearch === savedSearch) return;
                stopWaitingForSavedSearch();
                resolve();
            }
        );
    });
    waitUpdateIgnored.value = true;
    try {
        if (setupStoredArticleSSE) waitStoredArticles(uiId);
        const data = await useDoFetch('Actioned Articles', "/searchTrove/updateActionedArticles", options, uiId);
        if (data === false) {
            stopWaitingForSavedSearch();
            return;
        }
        await savedSearchUpdated;
        changedRows.forEach(({ row }) => {
            if (row.status === 'IgnoreArticle') row.status = 'QIgnored';
            else if (row.status === 'UnignoreArticle') row.status = 'New';
            else if (row.status === 'KnownToStore') row.status = 'Known';
        });
        undoHistory.value = [];
        selectedUndoAction.value = '';
        nextUndoActionId = 0;
        countSearchResults();
        updateActionButton();
    } finally {
        stopWaitingForSavedSearch();
        waitUpdateIgnored.value = false;
    }
}
//
// Initialisation
// Get passed Data
// console.log ('Passed Person: ', navStore.troveSearchName);
if (navStore.troveSearchName != '') {
    console.log('Passed Person: ', navStore.troveSearchName);
    const searchPerson = unstringifyName(navStore.troveSearchName);
    var nameParts = searchPerson.familyName.split(' ');
    var searchStr = nameParts[0];
    if (searchPerson.hasOwnProperty('givenNames')) {
        nameParts = searchPerson.givenNames.split(' ');
        searchStr += ' ' + nameParts[0];
    }
    searchFor.value = '"' + searchStr + '"';
    searchPhrase.value = true
    allStates.value = false;
    limitState.value = 'SA';
    if (searchPerson.hasOwnProperty('yearOfBirth')) {
        allYears.value = false;
        showLimitToDecade.value = true;
        limitDecade.value = searchPerson.yearOfBirth.slice(2, 5);
        if (limitDecade.value < '180') {
            limitDecade.value = '184';
        }
    }
}
onMounted(() => {
  if (navStore.troveSearchName !== '') {
    postSearch();
  }
});
</script>
//
<template>
    <div class="card">
        <details :open="showSavedSearchesToggle" @toggle="onSavedSearchesToggle">
            <summary>Show Saved Searches</summary>
            <div class="card-body d-flex flex-wrap align-items-center">
                <div class="form-check form-check-inline">
                    <input type="checkbox" class="form-check-input" v-model="showAllSearches"
                        id="checkboxShowAllSearches">
                    <label class="form-check-label" for="checkboxShowAllSearches">Show All Searches</label>
                </div>
                <div v-if="completedDecades.length > 0" class="d-inline-flex flex-wrap align-items-center">
                    <template v-for="(decadeSearch, index) in completedDecades" :key="index">
                        <button @click.prevent="searchCompletedDecade(decadeSearch)" type="button"
                            class="btn btn-primary btn-sm ms-2" style="font-size:12px; padding:2px 6px; line-height:1.3; white-space:pre-line;"
                            :disabled="combiningDecade === decadeSearch">
                            <span v-if="combiningDecade === decadeSearch" class="spinner-border spinner-border-sm me-1"
                                role="status" aria-hidden="true"></span>
                            {{ btnCompletedDecade(decadeSearch) }}
                        </button>
                    </template>
                </div>
            </div>
            <div class="card-body">
                <div v-if="userData.savedSearches.length == 0">No Saved Searches</div>
                <div v-else class="card-body p-0" style="max-height: 45vh; overflow-y:auto; line-height: 100%">
                    <table id="tableSearches" class="table table-bordered">
                        <thead class="mbhead">
                            <tr class="mbrow">
                                <th>Action</th>
                                <th>Done</th>
                                <th @click="sortBy('createdAt')" style="cursor:pointer" class="sortable">
                                    Created
                                    <i :class="getSortIcon('createdAt')" class="ms-1"></i>
                                </th>
                                <th @click="sortBy('searchDateTime')" style="cursor:pointer" class="sortable">
                                    Last Run
                                    <i :class="getSortIcon('searchDateTime')" class="ms-1"></i>
                                </th>
                                <th @click="sortBy('searchFields')" style="cursor:pointer" class="sortable">
                                    Search Parameters
                                    <i :class="getSortIcon('searchFields')" class="ms-1"></i>
                                </th>
                                <th>Search Id</th>
                                <th>Nbr Articles</th>
                                <th>Nbr Known</th>
                                <th>Nbr Ignored</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr v-for="(row, index) in sortedSearches" :key="index">
                                <template v-if="!row.done || (row.done && showAllSearches)">
                                    <!-- Action -->
                                    <td>
                                        <button class="btn btn-primary" 
                                        style="padding:0 6px; line-height:1; height:20px; font-size:12px;"
                                        @click="loadSavedSearch(row.searchFields)">Load</button>
                                        <button class="btn btn-danger" 
                                        style="padding:0 6px; line-height:1; height:20px; font-size:12px;"
                                        @click="checkDeleteSavedSearch(row.searchId)">Delete</button>
                                    </td>
                                    <!-- Done -->
                                    <td>
                                        <i v-if="row.done"
                                            class="bi bi-check-circle-fill text-success ms-2" title="All articles reviewed"
                                        ></i>
                                    </td>
                                    <!-- Created -->
                                    <td>
                                        {{ textSearchDate(row.createdAt) }}
                                    </td>
                                    <!-- Last Run -->
                                    <td>
                                        {{ textSearchDate(row.searchDateTime) }}
                                    </td>
                                    <!-- Search Parameters -->
                                    <td>
                                        {{ textSearchString(row.searchFields) }}
                                    </td>
                                    <!-- Search Id -->
                                    <td>
                                        {{ row.searchId }}
                                    </td>
                                    <!-- Nbr Articles -->
                                    <td>
                                        {{ row.searchTotalFound }}
                                    </td>
                                    <!-- Nbr Known -->
                                    <td>
                                        {{ row.knownCount }}
                                    </td>
                                    <!-- Nbr Ignored -->
                                    <td>
                                        {{ row.ignoredCount }}
                                    </td>
                                </template>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </details>
        <details :open="showSearchToggle" @toggle="onSearchToggle">
            <summary>Trove Search</summary>
            <div class="card-body">
                <!-- Search Input -->
                <div class="form-group">
                    <input type="text" class="form-control" v-model="searchFor" @keyup="changeSearchText()"
                        placeholder="Enter Search" autofocus>
                </div>
                <div>Restrict Search To</div>
                <div class="form-check form-check-inline">
                    <input type="checkbox" class="form-check-input" v-model="searchPhrase" @change="checkSearchPhrase"
                        id="checkboxSearchPhrase">
                    <label class="form-check-label" for="checkboxSearchPhrase">Search Proximate</label>
                </div>
                <div class="form-check form-check-inline">
                    <input type="checkbox" class="form-check-input" v-model="allStates" @change="checkIfLimitState"
                        id="checkboxAllStates">
                    <label class="form-check-label" for="checkboxAllStates">Include All States</label>
                </div>
                <div class="form-check form-check-inline">
                    <input type="checkbox" class="form-check-input" v-model="allYears" @change="checkIfAllYears"
                        id="checkboxAllYears">
                    <label class="form-check-label" for="checkboxAllYears">Include All Years</label>
                </div>
                <!--Radio group of States to Limit Search -->
                <div v-show="!allStates">
                    <div class="form-check form-check-inline" v-for="state in limitStates " :key="state" @change="changeSearch()">
                        <input class="form-check-input" type="radio" name=stateLimit :id="'radioState' + state"
                            :value="state" v-model="limitState">
                        <label class="form-check-label form-nowrap" :for="'radioState' + state">{{ state }}</label>
                    </div>
                </div>
                <div v-show="showLimitToDecade">
                    <!--Radio group of Decade to Limit Search -->
                    <div v-for="decade in limitDecades" :key="decade" class="form-check form-check-inline">
                        <input type="radio" class="form-check-input" name=decadeLimit :id="'radioDecade' + decade"
                            :value="decade.substring(0, 3)" v-model="limitDecade" @change="checkLimitDecade()">
                        <label class="form-check-label form-nowrap" :for="'radioDecade' + decade">{{ decade }}</label>
                    </div>
                </div>
                <div v-show="showLimitToYear" class="d-flex align-items-center flex-nowrap">
                    <input type="checkbox" class="form-check-input  form-check-inline" v-model="searchAllDecadeYears" @change="checkLimitYear()"
                        id="checkboxAllDecadeYears">
                    <label class="form-check-label" for="checkboxAllDecadeYears">Include All Decade Years&nbsp;</label>
                    <!--Radio group of Years to Limit Search -->
                    <div v-show="showLimitYear"> | Only Year &nbsp;
                        <div v-for="year in limitYears" :key="year" @change="changeSearch()" class="form-check form-check-inline">
                            <input type="radio" class="form-check-input" name=yearLimit :id="'radioYear' + year"
                                :value="year" v-model="limitYear">
                            <label class="form-check-label form-nowrap" :for="'radioYear' + year">{{ year
                                }}</label>
                        </div>
                    </div> 
                </div>
                <div class="form-group">
                    <input @click.prevent="postSearch()" :class="{ disabled: disableSearch || waitUpdateIgnored }"
                        :disabled="disableSearch || waitUpdateIgnored"
                        class="btn btn-primary" type="button" value="Search">
                </div>
            </div>
        </details>
    </div>
    <div v-if="!showSearchToggle" class="card">
        <div v-if="loading" class="container-fluid">
            <div class="card-body d-flex align-items-center gap-2">
                {{ loadingText }}
                <div class="spinner-border text-dark spinner-border-sm" role="status">
                    <span class="visually-hidden">Loading...</span>
                </div>
            </div>
        </div>
        <div v-else class="card-body">
            <div>
                <div>
                    <h3>Search Results</h3>
                    Search Id:{{ thisSearchId }} - Searched for "{{ thisSearchText }}" 
                </div> 
                <div>
                    <i v-if="searchAllCounts.nbrFound === searchAllCounts.nbrKnown + searchAllCounts.nbrIgnored"
                    class="bi bi-check-circle-fill text-success ms-2"
                    title="All articles reviewed"
                    ></i>
                    Articles Found: <b>{{ searchAllCounts.nbrFound }}</b> Loaded <b>{{searchResults.length}}</b> Articles Reviewed - New <b>{{ searchAllCounts.nbrNew }}</b>
                    - Known <b>{{ searchAllCounts.nbrKnown }}</b> - Less Relevant <b>{{ searchAllCounts.nbrLessRelevant }}</b>
                    - Ignored <b>{{ searchAllCounts.nbrIgnored }}</b>
                </div>
                <div class="d-flex justify-content-between align-items-center">
                    <div v-show="searchMaxPageNbr > 1" id="currentPage">
                        Page {{ visiblePageNbr }} of {{ searchMaxPageNbr }}
                        <button @click.prevent="chgVisiblePage(-1)" type="button" :disabled="disablePrev"
                            class="btn btn-primary ms-2">Prev Page
                        </button>
                        <button @click.prevent="chgVisiblePage(1)" type="button" :disabled="disableNext"
                            class="btn btn-primary ms-2">Next Page
                        </button>
                        <div class="form-check form-check-inline ms-2">
                            <input type="checkbox" class="form-check-input" v-model="autoNextPage"
                                id="checkboxAutoNextPage">
                            <label class="form-check-label" for="checkboxAutoNextPage">Auto Next Page</label>
                        </div>
                    </div>
                    <div id="actionButtons">
                        <button v-if="actionButtonText.length > 0" @click.prevent="updateActionedArticles()" type="button" class="btn btn-primary ms-2"
                            :disabled="disableUpdateIgnored || waitUpdateIgnored">
                            <span v-if="waitUpdateIgnored" class="spinner-border spinner-border-sm me-1" role="status" aria-hidden="true"></span>{{ waitUpdateIgnored ? "Saving..." : actionButtonText }}
                        </button>
                        <div v-if="undoHistory.length > 0" class="d-inline-flex align-items-center ms-2">
                            <select v-model="selectedUndoAction" class="form-select w-auto" aria-label="Select action to undo"
                                :disabled="waitUpdateIgnored">
                                <option v-for="action in undoHistory.slice().reverse()" :key="action.id" :value="action.id">
                                    {{ action.label }}
                                </option>
                            </select>
                            <button @click.prevent="undoSelectedActions" type="button" class="btn btn-primary ms-1"
                                title="Undo the selected action and all newer actions"
                                :disabled="waitUpdateIgnored || !selectedUndoAction">Undo
                            </button>
                        </div>
                    </div>
                </div>
                <div id="searchResultsCounts">
                    <i v-if="searchPageCounts.nbrShown === searchPageCounts.nbrKnown + searchPageCounts.nbrIgnored"
                    class="bi bi-check-circle-fill text-success ms-2"
                    title="All articles reviewed"
                    ></i>
                    Page <b>{{ visiblePageNbr }}</b> Showing <b>{{searchPageCounts.nbrShown}}</b> Article Status Counts - New <b>{{ searchPageCounts.nbrNew }}</b>
                    - Known <b>{{ searchPageCounts.nbrKnown }}</b> - Less Relevant <b>{{ searchPageCounts.nbrLessRelevant }}</b>
                    - Ignored <b>{{ searchPageCounts.nbrIgnored }}</b> 
                    - To Ignore <b>{{ searchPageCounts.nbrToIgnore }}</b>- To Unignore <b>{{ searchPageCounts.nbrToUnignore }}</b>
                </div>
                <div class="form-check-inline">
                    <input type="checkbox" class="form-check-input" id="toggleNewSwitch" v-model="toggleNew" @click="$event.target.blur()">
                    <label class="form-check-label" for="toggleNewSwitch">Show New Articles</label>
                </div>
                <div class="form-check-inline">
                    <input type="checkbox" class="form-check-input" id="toggleKnownSwitch" v-model="toggleKnown" @click="$event.target.blur()">
                    <label class="form-check-label" for="toggleKnownSwitch">Show Known Articles</label>
                </div>
                <div class="form-check-inline">
                    <input type="checkbox" class="form-check-input" id="toggleRelevantSwitch" v-model="toggleRelevant" @click="$event.target.blur()">
                    <label class="form-check-label" for="toggleRelevantSwitch">Show Less Relevant</label>
                </div>
                <div class="form-check-inline">
                    <input type="checkbox" class="form-check-input" id="toggleIgnoredSwitch" v-model="toggleIgnored" @click="$event.target.blur()">
                    <label class="form-check-label" for="toggleIgnoredSwitch">Show Ignored Articles</label>
                </div>
                <div class="form-check-inline">
                    <input type="checkbox" class="form-check-input" id="toggleHiddenSwitch" v-model="toggleShowHidden" @click="$event.target.blur()">
                    <label class="form-check-label" for="toggleHiddenSwitch">Show Hidden Articles</label>
                </div>
                <div id="returnedStates" v-show="showReturnedStates">
                    <span v-for="state in searchCountState" :key="state">
                        <span v-if="state.nbrFound > 0" v-text="state.label + ' (' + state.nbrFound + ')'"></span>
                    </span>
                </div>
                <div id="returnedDecade" v-show="showReturnedDecades">
                    <span v-for="(decade, index) in searchCountDecade" :key="index">
                        <span>{{ foundCount('D', decade, searchCountDecade.length - index - 1) }}</span>
                    </span>
                </div>
                <div id="returnedYears" v-show="showReturnedYears">
                    <span v-for="(year, index) in searchCountYear" :key="index">
                        <span>{{ foundCount('Y', year, searchCountYear.length - index - 1) }}</span>
                    </span>
                </div>
            </div>
            <div class="card-body pre-scrollable" style="max-height: 65vh; line-height: 100%">
                <table id="tableResults" class="table table-bordered">
                    <thead class="mbhead">
                        <tr class="mbrow">
                            <th>Row</th>
                            <th>Date</th>
                            <th>Article ID</th>
                            <th>Known</th>
                            <th>Relevant</th>
                            <th>Action</th>
                            <th>Link</th>
                            <th>Newspaper</th>
                            <th>Heading / Snippet</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="(row, index) in visibleRows" :key="row.id">
                            <td>
                            <!-- Row -->
                            {{ row.rowNbr }}
                            </td>
                            <!-- Date -->
                            <td :style="{backgroundColor: identifyDuplicateColour(row.articleMatch, row.id)}">
                                {{ row.date }}
                            </td>
                            <!-- Article Id -->
                            <td>
                                <template v-if="row.knownLists.length > 0">
                                    <div v-for="listEntry in row.knownLists"
                                        :key="`${row.id}-${listEntry.listId}`">
                                        <ArticleUrls v-if="listEntry.viewedIndex > -1"
                                            :key="`${row.id}-${listEntry.listId}-${listEntry.viewedIndex}`"
                                            :inline="false"
                                            :articleListArray="[{ idxViewedArticle: listEntry.viewedIndex, troveListId: listEntry.listId, troveArticleId: row.id }]">
                                        </ArticleUrls>
                                        <template v-else-if="listEntry.listId != 0">
                                            {{ row.id }}
                                            <p v-if="listEntry.listId < 0">
                                                {{ listEntry.listName }}
                                            </p>
                                            <a href="#" v-else-if="haveListLink(listEntry.listId)"
                                                @click.prevent="openList(listEntry.listId)">
                                                <br>{{ listEntry.listName }}
                                            </a>
                                            <p v-else>
                                                {{ listEntry.listName }}
                                            </p>
                                        </template>
                                        <template v-else>
                                            {{ row.id }}
                                        </template>
                                    </div>
                                </template>
                                <template v-else>
                                    {{ row.id }}
                                </template>
                            </td>
                            <!-- Known -->
                            <td>
                                {{ showStatus(row.status) }}
                            </td>
                            <!-- Relevent -->
                            <td v-if="row.relevance === 'very relevant'">
                                Yes
                            </td>
                            <td v-else>
                                No
                            </td>
                            <!-- Action -->
                             <td>
                                <template v-if="index == 0">
                                    <template v-if="getIgnoreUI(row.status)">
                                        <EditItem
                                        @click-item="ignoreArticleClick(row.rowNbr)"
                                        :action="getIgnoreUI(row.status).action"
                                        :icon="getIgnoreUI(row.status).icon"
                                        />
                                        {{ getIgnoreUI(row.status).filler }}
                                    </template>
                                    <template v-if="getAddListUI(row.status)">
                                        <EditItem
                                            @click-item="addedListClick(row.rowNbr)"
                                            :action="getAddListUI(row.status).action"
                                            :icon="getAddListUI(row.status).icon"
                                        />
                                        {{ getAddListUI(row.status).filler }}
                                    </template>
                                    <EditItem
                                        @click-item="hideRowClick(row.rowNbr)"
                                        :action="getHideUI(row.hidden).action"
                                        :icon="getHideUI(row.hidden).icon"
                                    />
                                </template>
                            </td>
                            <!-- Link -->
                            <td>
                                <a :href="row.troveUrl" target="_blank" @click.prevent="openTroveLinks(row)">
                                    <template v-if="index === 0">
                                        <span class="hotkey">T</span>rove
                                    </template>
                                    <template v-else>
                                        Trove
                                    </template>
                                </a>
                            </td>
                            <!-- Newspaper -->
                            <td>
                                {{ row.title.title }}
                            </td>
                            <!-- Heading / Snippet -->
                            <td>
                                {{ row.heading }}<br><i>{{ row.snippet }}</i><br><span v-html="boldFirstSearchWord(row.textSnip)"></span>
                                <template v-if="identifyFollowingDuplicate(row.id).length > 0">
                                    <br>This Article matched by <b>{{ identifyFollowingDuplicate(row.id).join(', ') }}</b>
                                </template>
                                <template v-if="identifyDuplicate(row.articleMatch)">
                                    <br>This Article match level <b>{{ row.articleMatch }} to {{ row.duplicateOfId }}</b>
                                </template>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
    </div>
    <Teleport to="#positionModals">
        <ModalCheckDeleteSearch v-if="showCheckDeleteSearch" @close="showCheckDeleteSearch = false"
            @confirm="deleteSavedSearch()"
            :deleteSearchId="toDeleteSearchId" />
    </Teleport>
</template>

<style>
.hotkey {
    text-decoration: underline;
    text-decoration-thickness: 2px;
    text-underline-offset: 2px;
}
#tableSearches {
    border-collapse: separate;
    border-spacing: 0;
}

#tableSearches thead {
    position: sticky;
    top: 0;
    z-index: 1000;
}

#tableSearches thead th {
    background: #fff;
    position: sticky;
    top: 0;
    z-index: 1001;
}

.sortable {
    cursor: pointer;
    user-select: none;
}

.sortable:hover {
    background-color: #f8f9fa;
}
</style>
