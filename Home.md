Welcome to the BAG_to_CSV wiki!
<pre>
<?xml version="1.0" encoding="ISO-8859-1"?><!-- het schema voor de BAG staat op http://www.kadaster.nl/web/show?id=150593 --><!-- ik heb veel ruzie met de laatste slash in bag_LVC, vandaar dat ik een nieuwe namespace bag: heb geïntroduceerd -->
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform" xmlns:php="http://php.net/xsl"
	xmlns:xb="http://www.kadaster.nl/schemas/bag-verstrekkingen/extract-deelbestand-lvc/v20090901"
	xmlns:bag_LVC="http://www.kadaster.nl/schemas/imbag/lvc/v20090901" xmlns:gml="http://www.opengis.net/gml" xmlns:xlink="http://www.w3.org/1999/xlink"
	xmlns:bagtype="http://www.kadaster.nl/schemas/imbag/imbag-types/v20090901" xmlns:nen5825="http://www.kadaster.nl/schemas/imbag/nen5825/v20090901"
	xmlns:bag5825="http://www.kadaster.nl/schemas/imbag/nen5825/v20090901/"
	xmlns:product_LVC="http://www.kadaster.nl/schemas/bag-verstrekkingen/extract-producten-lvc/v20090901"
	xmlns:selecties-extract="http://www.kadaster.nl/schemas/bag-verstrekkingen/extract-selecties/v20090901"
	xmlns:bag="http://www.kadaster.nl/schemas/imbag/lvc/v20090901/" xmlns:bagt="http://www.kadaster.nl/schemas/imbag/imbag-types/v20090901/"
	xmlns:xsd="http://www.w3.org/2001/XMLSchema#" xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#">
	<xsl:output method="xml" version="1.0" indent="yes" encoding="UTF-8"/>
	<xsl:template match="/">\n
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Nummeraanduiding"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Verblijfsobject"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Standplaats"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Ligplaats"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Pand"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:OpenbareRuimte"/>
<xsl:apply-templates select="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Woonplaats"/>
	</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Nummeraanduiding"><xsl:value-of 
			select="bag_LVC:identificatie"/>_<xsl:value-of 
			select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:identificatie"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:huisnummer"/>|<xsl:value-of 
			select="bag_LVC:officieel"/>|<xsl:apply-templates 
			select="bag_LVC:huisletter"/>|<xsl:apply-templates 
			select="bag_LVC:huisnummertoevoeging"/>|<xsl:apply-templates 
			select="bag_LVC:postcode"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
			select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
			select="bag_LVC:inOnderzoek"/>|<xsl:value-of 
			select="bag_LVC:typeAdresseerbaarObject"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
			select="bag_LVC:bron/bagtype:documentnummer"/>|<xsl:apply-templates 
			select="bag_LVC:gerelateerdeWoonplaats/bag_LVC:identificatie"/>|<xsl:value-of 
			select="bag_LVC:nummeraanduidingStatus"/>|<xsl:value-of
			select="bag_LVC:gerelateerdeOpenbareRuimte/bag_LVC:identificatie"/><xsl:text>&#xa;</xsl:text>
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:OpenbareRuimte"><xsl:value-of 
		select="bag_LVC:identificatie"/>_<xsl:value-of
		select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
		select="bag_LVC:identificatie"/>|<xsl:value-of 
		select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
		select="bag_LVC:openbareRuimteNaam"/>|<xsl:value-of 
		select="bag_LVC:officieel"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
		select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
		select="bag_LVC:inOnderzoek"/>|<xsl:value-of 
		select="bag_LVC:openbareRuimteType"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
		select="bag_LVC:bron/bagtype:documentnummer"/>|<xsl:apply-templates 
		select="nen5825:VerkorteOpenbareruimteNaam"/>|<xsl:value-of 
		select="bag_LVC:openbareruimteStatus"/>|<xsl:value-of
		select="bag_LVC:gerelateerdeWoonplaats/bag_LVC:identificatie"/><xsl:text>&#xa;</xsl:text>
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Verblijfsobject"><xsl:value-of 
		select="bag_LVC:identificatie"/>_<xsl:value-of
		select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of
		select="bag_LVC:gerelateerdeAdressen/bag_LVC:hoofdadres/bag_LVC:identificatie"/>|(<xsl:apply-templates 
		select="bag_LVC:gerelateerdeAdressen/bag_LVC:nevenadres/bag_LVC:identificatie"/>)|<xsl:value-of 
		select="bag_LVC:identificatie"/>|<xsl:value-of 	
		select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
		select="bag_LVC:officieel"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
		select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
		select="bag_LVC:inOnderzoek"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
		select="bag_LVC:bron/bagtype:documentnummer"/>|(<xsl:apply-templates 
		select="bag_LVC:gebruiksdoelVerblijfsobject"/>)|<xsl:value-of 
		select="bag_LVC:oppervlakteVerblijfsobject"/>|<xsl:value-of 
		select="bag_LVC:verblijfsobjectStatus"/>|(<xsl:apply-templates 
		select="bag_LVC:gerelateerdPand/bag_LVC:identificatie"/>)|POINT(<xsl:value-of 
		select="normalize-space(bag_LVC:verblijfsobjectGeometrie/gml:Point/gml:pos)"/>)
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Standplaats"><xsl:value-of 
		select="bag_LVC:identificatie"/>_<xsl:value-of
		select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of
		select="bag_LVC:gerelateerdeAdressen/bag_LVC:hoofdadres/bag_LVC:identificatie"/>|(<xsl:apply-templates 
		select="bag_LVC:gerelateerdeAdressen/bag_LVC:nevenadres/bag_LVC:identificatie"/>)|<xsl:value-of 
		select="bag_LVC:identificatie"/>|<xsl:value-of 
		select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
		select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
		select="bag_LVC:officieel"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
		select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
		select="bag_LVC:inOnderzoek"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
		select="bag_LVC:bron/bagtype:documentnummer"/>|<xsl:value-of 
		select="bag_LVC:standplaatsStatus"/>|POLYGON((<xsl:value-of select="normalize-space(bag_LVC:standplaatsGeometrie/gml:Polygon/gml:exterior/gml:LinearRing/gml:posList)"/>))
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Ligplaats"><xsl:value-of 
			select="bag_LVC:identificatie"/>_<xsl:value-of
			select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of
			select="bag_LVC:gerelateerdeAdressen/bag_LVC:hoofdadres/bag_LVC:identificatie"/>|(<xsl:apply-templates 
			select="bag_LVC:gerelateerdeAdressen/bag_LVC:nevenadres"/>)|<xsl:value-of 
			select="bag_LVC:identificatie"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:officieel"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
			select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
			select="bag_LVC:inOnderzoek"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
			select="bag_LVC:bron/bagtype:documentnummer"/>|<xsl:value-of 
			select="bag_LVC:ligplaatsStatus"/>|POLYGON((<xsl:value-of 
				select="normalize-space(bag_LVC:ligplaatsGeometrie/gml:Polygon/gml:exterior/gml:LinearRing/gml:posList)"/>))
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Pand"><xsl:value-of 
			select="bag_LVC:identificatie"/>_<xsl:value-of
			select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:identificatie"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:officieel"/>|<xsl:value-of 
			select="bag_LVC:bouwjaar"/>|<xsl:value-of 
			select="bag_LVC:pandstatus"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
			select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
			select="bag_LVC:inOnderzoek"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
			select="bag_LVC:bron/bagtype:documentnummer"/>|POLYGON((<xsl:value-of 
			select="normalize-space(bag_LVC:pandGeometrie/gml:Polygon/gml:exterior/gml:LinearRing/gml:posList)"/>))
</xsl:template>
	<xsl:template match="xb:BAG-Extract-Deelbestand-LVC/xb:antwoord/xb:producten/product_LVC:LVC-product/bag_LVC:Woonplaats"><xsl:value-of 
			select="bag_LVC:identificatie"/>_<xsl:value-of
			select="bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid"/>_<xsl:value-of
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:identificatie"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordInactief"/>|<xsl:value-of 
			select="bag_LVC:aanduidingRecordCorrectie"/>|<xsl:value-of 
			select="bag_LVC:officieel"/>|<xsl:value-of 
			select="bag_LVC:woonplaatsNaam"/>|<xsl:value-of 
			select="bag_LVC:woonplaatsStatus"/>|<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,9,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,11,2)"
					/>:<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,13,2)"
					/>.<xsl:value-of select="substring(bag_LVC:tijdvakgeldigheid/bagtype:begindatumTijdvakGeldigheid,15,2)"
					/>|<xsl:apply-templates 
			select="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"/>|<xsl:value-of 
			select="bag_LVC:inOnderzoek"/>|<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,1,4)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,5,2)"
					/>-<xsl:value-of select="substring(bag_LVC:bron/bagtype:documentdatum,7,2)"
					/>|<xsl:value-of 
			select="bag_LVC:bron/bagtype:documentnummer"/>|MULTIPOLYGON(((<xsl:value-of 
			select="normalize-space(bag_LVC:woonplaatsGeometrie/gml:Polygon/gml:exterior/gml:LinearRing/gml:posList)"/>)))
</xsl:template>

<xsl:template match="bag_LVC:tijdvakgeldigheid/bagtype:einddatumTijdvakGeldigheid"><xsl:value-of select="substring(.,1,4)"
					/>-<xsl:value-of select="substring(.,5,2)"
					/>-<xsl:value-of select="substring(.,7,2)"
					/><xsl:text> </xsl:text><xsl:value-of select="substring(.,9,2)"
					/>:<xsl:value-of select="substring(.,11,2)"
					/>:<xsl:value-of select="substring(.,13,2)"
					/>.<xsl:value-of select="substring(.,15,2)"
					/></xsl:template>
<xsl:template match="bag_LVC:huisletter"><xsl:value-of select="."/></xsl:template>
<xsl:template match="bag_LVC:huisnummertoevoeging"><xsl:value-of select="."/></xsl:template>
<xsl:template match="bag_LVC:postcode"><xsl:value-of select="."/></xsl:template>
<xsl:template match="bag_LVC:gerelateerdeWoonplaats/bag_LVC:identificatie"><xsl:value-of select="."/></xsl:template>
<xsl:template match="bag_LVC:gerelateerdeAdressen/bag_LVC:nevenadres"><xsl:value-of select="bag_LVC:identificatie"/><xsl:apply-templates select="bag_LVC:nevenadres[2]/bag_LVC:identificatie"/><xsl:if test="position()!=last()">, </xsl:if></xsl:template>
<xsl:template match="nen5825:VerkorteOpenbareruimteNaam"><xsl:value-of select="."/></xsl:template>
<xsl:template match="bag_LVC:gebruiksdoelVerblijfsobject"><xsl:value-of select="."/><xsl:apply-templates select="../bag_LVC:gebruiksdoelVerblijfsobject[position()+1]"/><xsl:if test="position()!=last()">, </xsl:if></xsl:template>
<xsl:template match="bag_LVC:gerelateerdPand/bag_LVC:identificatie"><xsl:value-of select="."/><xsl:apply-templates select="../../bag_LVC:gerelateerdPand[position()+1]/bag_LVC:identificatie"/><xsl:if test="position()!=last()">, </xsl:if></xsl:template>
</xsl:stylesheet>
</pre>